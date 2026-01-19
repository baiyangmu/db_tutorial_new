# MyDB 多用户并发执行支持规划

## 项目目标
为 MyDB 添加多用户并发执行能力，允许多个进程/线程同时访问数据库，不考虑完整的 ACID 事务支持，重点解决并发读写的安全性问题。

## 当前状态分析

### 现有限制
- ✗ 单线程设计，无并发控制
- ✗ 无锁机制，无法防止数据竞争
- ✗ Pager 缓存非线程安全
- ✗ B-Tree 修改操作非原子性
- ✗ 无进程间通信机制

### 现有优势
- ✓ 页式存储便于加锁粒度控制
- ✓ B-Tree 结构支持乐观并发控制
- ✓ 读操作与写操作分离明确
- ✓ 模块化架构便于改造

## 技术方案规划

### 阶段一：基础并发控制机制

#### 1.1 文件级锁实现
**目标**: 实现最基本的数据库访问互斥

**实现方案**:
- 使用 POSIX `fcntl()` 实现文件锁（Linux/macOS）
- 在 `pager_open()` 时获取共享锁（读）或排他锁（写）
- 在 `db_close()` 时释放锁
- 支持锁超时和死锁检测

**涉及模块**:
- `src/impl/pager.c` - 添加锁获取/释放函数
- `src/include/pager.h` - 新增锁相关接口

**代码改动**:
```c
// pager.h 新增
typedef enum {
    LOCK_NONE = 0,
    LOCK_SHARED = 1,    // 读锁
    LOCK_EXCLUSIVE = 2   // 写锁
} LockLevel;

int pager_acquire_lock(Pager* pager, LockLevel level);
int pager_release_lock(Pager* pager);
```

**优先级**: P0 (必须)
**预计复杂度**: 低
**风险**: 性能开销，可能阻塞所有写操作

---

#### 1.2 读写锁（Reader-Writer Lock）
**目标**: 允许多个读操作并发，写操作独占

**实现方案**:
- 使用 pthread_rwlock 或自定义实现
- 读操作获取共享锁，写操作获取排他锁
- 在 `execute_select()` 中获取读锁
- 在 `execute_insert()`/`execute_delete()` 中获取写锁

**涉及模块**:
- `src/impl/sql_executor.c` - 在执行层面添加锁
- `src/impl/btree.c` - B-Tree 操作级别的锁

**代码改动**:
```c
// btree.h 新增
typedef struct {
    pthread_rwlock_t rwlock;
    int readers;
    int writers;
} TableLock;

int table_lock_read(Table* table);
int table_lock_write(Table* table);
int table_unlock(Table* table);
```

**优先级**: P0 (必须)
**预计复杂度**: 中
**风险**: 死锁可能性，需要锁顺序规则

---

### 阶段二：页面级并发控制

#### 2.1 页面缓存线程安全改造
**目标**: 使 Pager 的页面缓存支持并发访问

**实现方案**:
- 为每个页面添加独立的互斥锁（page-level locking）
- 使用引用计数防止页面被提前释放
- 实现 LRU 淘汰策略时需要全局锁保护

**涉及模块**:
- `src/impl/pager.c` - 核心改造

**代码改动**:
```c
// pager.c 内部结构修改
typedef struct {
    void* page_data;
    uint32_t page_num;
    bool is_dirty;
    pthread_mutex_t page_lock;  // 新增：页面级锁
    int ref_count;               // 新增：引用计数
} CachedPage;

// 新增 API
CachedPage* get_page_with_lock(Pager* pager, uint32_t page_num, int lock_type);
void release_page(Pager* pager, CachedPage* page);
```

**优先级**: P0 (必须)
**预计复杂度**: 高
**风险**: 死锁、性能下降、内存管理复杂化

---

#### 2.2 B-Tree 节点分裂并发处理
**目标**: 处理插入时的节点分裂并发冲突

**实现方案**:
- 分裂过程中锁定父节点和子节点
- 使用 "锁耦合" (lock coupling) 技术：先锁子节点，再释放父节点
- 分裂完成前阻止其他线程访问相关节点

**涉及模块**:
- `src/impl/btree.c` - `leaf_node_split()`, `internal_node_insert()`

**代码改动**:
```c
// btree.c 修改
void leaf_node_split_concurrent(
    Table* table,
    uint32_t page_num,
    pthread_mutex_t* parent_lock  // 父节点锁传递
);

// 锁顺序规则：从根到叶，从左到右
```

**优先级**: P1 (重要)
**预计复杂度**: 高
**风险**: 复杂的锁协议，可能引入新 bug

---

### 阶段三：并发查询优化

#### 3.1 MVCC (Multi-Version Concurrency Control) 基础
**目标**: 读操作不阻塞写操作，提高并发性能

**实现方案**:
- 为每行数据添加版本号字段
- 读操作读取一致性快照（snapshot isolation）
- 写操作创建新版本，而非直接修改

**涉及模块**:
- `src/impl/schema.c` - 添加隐藏的版本列
- `src/impl/btree.c` - 修改插入/删除逻辑
- `src/impl/sql_executor.c` - 查询时过滤版本

**代码改动**:
```c
// schema.h 新增
typedef struct {
    uint64_t version;        // 版本号
    uint64_t created_txn;    // 创建者事务ID
    uint64_t deleted_txn;    // 删除者事务ID (0表示未删除)
} RowVersion;

// 每行增加 16 字节元数据
```

**优先级**: P2 (可选)
**预计复杂度**: 极高
**风险**: 存储开销大，垃圾回收复杂

---

#### 3.2 游标并发安全
**目标**: 多个游标可以同时遍历表

**实现方案**:
- 游标持有当前页面的读锁
- 移动到下一页时，先锁新页，再释放旧页
- 处理遍历过程中表结构变化的情况

**涉及模块**:
- `src/impl/btree.c` - `cursor_advance()`, `cursor_value()`

**代码改动**:
```c
// btree.h 修改
typedef struct {
    Table* table;
    uint32_t page_num;
    uint32_t cell_num;
    bool end_of_table;
    CachedPage* locked_page;  // 新增：持有的锁定页面
} Cursor;

void cursor_advance_concurrent(Cursor* cursor);
```

**优先级**: P1 (重要)
**预计复杂度**: 中
**风险**: 遍历期间表被修改导致不一致

---

### 阶段四：进程间通信与协调

#### 4.1 共享内存页面缓存
**目标**: 多个进程共享页面缓存，减少 I/O

**实现方案**:
- 使用 POSIX 共享内存 (`shm_open()`)
- 使用进程间信号量保护共享区域
- 实现分布式 LRU 缓存

**涉及模块**:
- `src/impl/pager.c` - 完全重写缓存机制

**代码改动**:
```c
// pager.h 新增
typedef struct {
    int shm_fd;                    // 共享内存文件描述符
    void* shm_addr;                // 映射地址
    sem_t* cache_sem;              // 缓存访问信号量
    SharedPageCache* shared_cache; // 共享缓存结构
} SharedPager;

SharedPager* pager_open_shared(const char* filename, const char* shm_name);
```

**优先级**: P2 (可选)
**预计复杂度**: 极高
**风险**: 跨平台兼容性，调试困难

---

#### 4.2 死锁检测与恢复
**目标**: 自动检测并解决死锁

**实现方案**:
- 维护等待图（wait-for graph）
- 周期性检测环路
- 选择牺牲者回滚（abort one transaction）

**涉及模块**:
- 新模块 `src/impl/lock_manager.c`

**代码改动**:
```c
// lock_manager.h
typedef struct {
    int thread_id;
    int waiting_for;
    LockType lock_type;
    uint32_t resource_id;
} LockRequest;

typedef struct {
    LockRequest* requests;
    int num_requests;
    pthread_t detector_thread;  // 后台死锁检测线程
} LockManager;

int detect_deadlock(LockManager* lm);
void abort_transaction(int thread_id);
```

**优先级**: P1 (重要)
**预计复杂度**: 极高
**风险**: 可能误判，性能开销

---

### 阶段五：并发性能优化

#### 5.1 无锁数据结构
**目标**: 使用原子操作替代部分锁

**实现方案**:
- 使用 C11 `_Atomic` 或 GCC `__atomic_*` 内置函数
- 对引用计数、状态标志使用原子操作
- 实现 lock-free 队列用于日志记录

**涉及模块**:
- `src/impl/pager.c` - 引用计数
- 新模块 `src/impl/atomic_queue.c`

**代码改动**:
```c
// 使用原子操作
#include <stdatomic.h>

typedef struct {
    void* page_data;
    atomic_int ref_count;        // 原子引用计数
    atomic_bool is_locked;       // 自旋锁标志
} AtomicPage;

// CAS 操作示例
bool try_lock_page(AtomicPage* page) {
    bool expected = false;
    return atomic_compare_exchange_strong(&page->is_locked, &expected, true);
}
```

**优先级**: P2 (可选)
**预计复杂度**: 高
**风险**: 难以调试，平台相关性强

---

#### 5.2 并发基准测试
**目标**: 测量并发性能，发现瓶颈

**实现方案**:
- 编写多线程压测程序
- 测试场景：
  - 纯读负载（100% SELECT）
  - 读写混合（90% SELECT, 10% INSERT）
  - 纯写负载（100% INSERT）
  - 冲突场景（多线程插入相同范围的主键）

**涉及模块**:
- 新目录 `src/benchmark/`

**代码示例**:
```c
// benchmark/concurrent_bench.c
void* reader_thread(void* arg) {
    DB* db = (DB*)arg;
    for (int i = 0; i < 10000; i++) {
        execute_select(db, "select * from users where id > 100 limit 10");
    }
    return NULL;
}

void* writer_thread(void* arg) {
    DB* db = (DB*)arg;
    for (int i = 0; i < 1000; i++) {
        execute_insert(db, "insert into users ...");
    }
    return NULL;
}

int main() {
    pthread_t readers[10], writers[2];
    // 启动 10 个读线程，2 个写线程
    // 测量吞吐量和延迟
}
```

**优先级**: P0 (必须)
**预计复杂度**: 低
**风险**: 无

---

## 实施顺序建议

### 第一批（基础功能，2-3 周）
1. ✅ 文件级锁实现（1.1）
2. ✅ 读写锁（1.2）
3. ✅ 页面缓存线程安全改造（2.1）
4. ✅ 并发基准测试框架（5.2）

### 第二批（核心并发，3-4 周）
5. ✅ B-Tree 节点分裂并发处理（2.2）
6. ✅ 游标并发安全（3.2）
7. ✅ 死锁检测基础版（4.2）

### 第三批（优化，2-3 周）
8. ⏸ 无锁数据结构（5.1）
9. ⏸ MVCC 基础版（3.1）- 视需求而定
10. ⏸ 共享内存缓存（4.1）- 视需求而定

## 技术风险评估

### 高风险项
- **B-Tree 并发修改**: 锁协议复杂，容易引入死锁
- **页面缓存改造**: 影响核心性能，回退困难
- **MVCC 实现**: 存储格式变更，不兼容旧数据

### 中风险项
- **读写锁**: 可能降低单线程性能
- **死锁检测**: 检测算法可能有 bug

### 低风险项
- **文件级锁**: 成熟技术，风险小
- **基准测试**: 独立模块，无影响

## 兼容性考虑

### 向后兼容
- 锁机制对单用户透明，无需修改 API
- 数据库文件格式不变（除非实现 MVCC）
- 现有测试用例应全部通过

### 向前兼容
- 预留扩展字段用于未来事务支持
- 设计时考虑 WAL（Write-Ahead Logging）接口

## 测试策略

### 单元测试
- 锁获取/释放正确性
- 页面引用计数准确性
- 原子操作的原子性验证

### 集成测试
- 多线程并发读写
- 边界条件：空表、满页、节点分裂
- 错误恢复：锁超时、死锁

### 压力测试
- 100 并发连接持续 1 小时
- 内存泄漏检测（Valgrind）
- 锁竞争分析（perf, DTrace）

## 性能目标

### 预期指标
- 纯读负载：线性扩展到 CPU 核心数
- 读写混合：达到单线程性能的 50-70%
- 锁等待时间：< 10ms (P99)
- 死锁率：< 0.01%

### 降级方案
- 如果性能不达标，降级为粗粒度锁（表级锁）
- 提供配置选项关闭并发功能

## 文档与规范

### 需要更新的文档
- `CLAUDE.md`: 新增并发控制章节
- `README.md`: 说明多用户使用方式
- `src/REFACTORING.md`: 记录架构变更

### 新增文档
- `CONCURRENT_DESIGN.md`: 详细设计文档
- `LOCK_PROTOCOL.md`: 锁协议规范
- `BENCHMARK_RESULTS.md`: 性能测试报告

## 开发资源

### 参考资料
- SQLite 的锁机制实现
- PostgreSQL MVCC 设计
- "Database Internals" by Alex Petrov
- "Transaction Processing" by Jim Gray

### 所需工具
- Helgrind（线程错误检测）
- ThreadSanitizer（数据竞争检测）
- perf（性能分析）
- gdb + 多线程调试

---

**创建日期**: 2026-01-19
**状态**: 规划阶段
**负责人**: AI Assistant
**预计总工期**: 8-12 周
