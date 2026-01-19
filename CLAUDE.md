# CLAUDE.md - AI Assistant Guide for MyDB

This document provides comprehensive guidance for AI assistants working on the MyDB project. It covers codebase structure, development workflows, and key conventions.

## Project Overview

**MyDB** is a lightweight relational database engine built from scratch in C, featuring:
- B+Tree storage with automatic node splitting
- SQL parser supporting CREATE, INSERT, SELECT, DELETE
- Multi-table catalog with persistent metadata
- Multiple execution modes: CLI, C library, WebAssembly
- Zero external dependencies (only standard C library)

**Project Philosophy:**
- Educational value with practical implementation
- Single-file simplicity (db.c) with modular refactored version
- Cross-platform support (Linux, macOS, WebAssembly)
- Clear separation of concerns across modules

## Repository Structure

```
db_tutorial_new/
├── src/                    # Main source directory
│   ├── include/           # Header files (modular architecture)
│   │   ├── btree.h       # B+Tree operations
│   │   ├── catalog.h     # Multi-table catalog management
│   │   ├── mydb.h        # Public API interface
│   │   ├── pager.h       # Page cache and disk I/O
│   │   ├── repl.h        # Interactive command-line
│   │   ├── schema.h      # Table schema definitions
│   │   ├── sql_executor.h # SQL statement execution
│   │   └── util.h        # Utility functions
│   │
│   ├── impl/              # Implementation files
│   │   ├── btree.c       # ~900 lines - B+Tree implementation
│   │   ├── catalog.c     # ~250 lines - Catalog management
│   │   ├── mydb.c        # ~400 lines - API implementation
│   │   ├── pager.c       # ~150 lines - Page management
│   │   ├── repl.c        # ~100 lines - REPL loop
│   │   ├── schema.c      # ~200 lines - Schema handling
│   │   ├── sql_executor.c # ~800 lines - SQL execution
│   │   └── util.c        # ~300 lines - Utilities
│   │
│   ├── test/              # Unit tests
│   │   ├── test_main.c
│   │   ├── test_schema.c
│   │   ├── test_util.c
│   │   └── README.md
│   │
│   ├── frontEnd/          # Frontend examples
│   │   ├── demo.html
│   │   ├── pythonUseDemo.py
│   │   └── wasmDemo/
│   │
│   ├── db.c               # Legacy single-file implementation (3175 lines)
│   ├── sql_parser.c       # SQL syntax parser
│   ├── sql_lexer.c        # SQL tokenizer
│   ├── libmydb.h          # Library interface header
│   ├── main.c             # Main entry point
│   ├── Makefile           # Build configuration
│   ├── REFACTORING.md     # Refactoring documentation
│   └── SUMMARY.md         # Refactoring summary
│
├── original/              # Original tutorial code (archived)
├── README.md              # User-facing documentation (bilingual)
├── LICENSE
└── .gitignore
```

## Architecture Overview

### Module Dependencies

```
main.c
  └─> repl.h (Interactive interface)
      └─> sql_executor.h (SQL execution engine)
          ├─> btree.h (B+Tree storage)
          │   ├─> catalog.h (Table catalog)
          │   ├─> pager.h (Page management)
          │   └─> schema.h (Schema definitions)
          └─> util.h (Utility functions)

sql_parser.c & sql_lexer.c (Independent parsing layer)
```

### Key Modules

#### 1. **pager** (Page Management Layer)
- **Purpose**: Low-level disk I/O and page caching
- **Key Functions**:
  - `pager_open()` - Opens database file
  - `get_page()` - Retrieves page with caching (max 400 pages)
  - `pager_flush()` - Writes dirty pages to disk
  - `get_unused_page_num()` - Allocates new pages
- **Important**: 4KB page size, lazy loading, flush on close

#### 2. **schema** (Table Schema Layer)
- **Purpose**: Column definitions and row size calculations
- **Key Types**:
  - `ColumnType`: `TYPE_INT`, `TYPE_STRING`, `TYPE_TIMESTAMP`
  - `TableSchema`: Column definitions and row metadata
- **Key Functions**:
  - `parse_column_type()` - Parses column type strings
  - `compute_row_size()` - Calculates dynamic row size
  - `schema_col_index()` - Finds column by name
- **Constraints**: Max 100 columns, first column must be INT (primary key)

#### 3. **catalog** (Multi-Table Catalog)
- **Purpose**: Database-wide table metadata in Page 0
- **Structure**:
  ```
  Page 0 Layout:
  - Magic: 0x44544231 ("DTB1")
  - Version: 2
  - num_tables: Current table count (max 32)
  - schemas_start_page: Schema blob location
  - Table entries: [name, root_page, schema_index]
  ```
- **Key Functions**:
  - `catalog_init()` - Initializes empty catalog
  - `catalog_find()` - Looks up table by name
  - `catalog_add_table()` - Adds new table entry
  - `load_schemas_for_db()` / `save_schemas_for_db()` - Schema persistence

#### 4. **btree** (B+Tree Storage Engine)
- **Purpose**: Indexed storage with automatic splitting
- **Node Structure**:
  - Common header: node_type (1B), is_root (1B), parent_pointer (4B)
  - Leaf nodes: num_cells, next_leaf (linked list), cells with key+value
  - Internal nodes: num_keys, right_child, cells with child_pointer+key
- **Key Functions**:
  - `db_open()` / `db_close()` - Database lifecycle
  - `table_find()` - Binary search for key
  - `leaf_node_insert()` - Insert with automatic splitting
  - `cursor_advance()` - Navigate through rows
- **Important**: Primary key on first column, no node merging implemented

#### 5. **sql_executor** (SQL Execution Layer)
- **Purpose**: Statement preparation and execution
- **Key Functions**:
  - `prepare_statement()` - Parses SQL into Statement structure
  - `execute_insert()` - Inserts row with duplicate key checking
  - `execute_select()` - Query with WHERE, ORDER BY, LIMIT, OFFSET
  - `execute_delete()` - Delete with primary key requirement
  - `eval_expr_to_bool()` - Evaluates AST expressions
- **Supported SQL**:
  - CREATE TABLE: `create table users (id int, name string, ...)`
  - INSERT: `insert into users 1 Alice alice@example.com`
  - SELECT: `select * from users where id > 10 order by id desc limit 10`
  - DELETE: `delete from users where id = 5`
  - USE: `use users` (switch active table)

#### 6. **sql_parser** & **sql_lexer** (Parsing Layer)
- **Purpose**: Tokenization and AST generation
- **AST Support**: WHERE clause expressions with AND/OR/NOT, BETWEEN, IN, comparisons
- **Files**: Independent from main codebase, used by sql_executor

#### 7. **repl** (Interactive Interface)
- **Purpose**: User interaction and meta-commands
- **Meta Commands**:
  - `.exit` - Exit and save
  - `.btree` - Show B-Tree structure
  - `.constants` - Display internal constants
- **Key Functions**: `read_input()`, `do_meta_command()`

#### 8. **mydb** (Public API Layer)
- **Purpose**: Library interface with JSON output
- **API Functions**:
  - `mydb_open()` / `mydb_close()` - Standard C API
  - `mydb_execute_json()` - Execute SQL, return JSON
  - `mydb_open_with_ems()` - Emscripten version for WebAssembly
- **JSON Format**:
  ```json
  {"ok": true, "rows": [{"id": 1, "name": "Alice"}]}
  {"ok": false, "error": "duplicate_key"}
  ```

#### 9. **util** (Utility Functions)
- **Purpose**: Common operations and helpers
- **Key Functions**:
  - `parse_int()` / `parse_int64()` - String parsing
  - `row_get_int()` / `row_get_string()` - Row data access
  - `sb_*()` - String buffer operations for JSON building
  - `print_row_dynamic()` - Display row data

## Build System

### Standard Build (Makefile)

```bash
# Build main executable
cd src
make                    # Creates bin/mydb

# Run with database file
make run                # Runs ./bin/mydb ../mydb.db

# Build as library
make lib                # Creates libmydb.so and libmydb.a in bin/

# Clean build artifacts
make clean
```

### WebAssembly Build

```bash
cd src
make run_wasm           # Creates bin/mydb.js and bin/mydb.wasm

# Serve with HTTP server
python3 -m http.server --directory bin 8000
# Use /persistent for IDBFS in browser
```

**WASM Flags**: ASYNCIFY, FORCE_FILESYSTEM, IDBFS for persistent storage

### Testing

```bash
cd src
make test               # Compile tests
make run-test          # Run test suite

# Individual tests
./bin/test_schema
./bin/test_util
```

**Test Coverage**:
- Schema: Column type parsing, row size calculation, column indexing
- Util: Integer parsing, string buffers, JSON escaping

## Development Workflows

### Adding a New Feature

1. **Identify the appropriate module** based on responsibility
2. **Read existing code** in that module first (use Read tool)
3. **Update header file** in `include/` with new declarations
4. **Implement in** corresponding `impl/` file
5. **Add tests** in `test/` directory
6. **Update documentation** if user-facing

### Modifying SQL Functionality

1. **sql_lexer.c**: Add new tokens if needed
2. **sql_parser.c**: Update grammar and AST generation
3. **sql_executor.c**: Implement execution logic
4. **Test with REPL**: `./bin/mydb test.db`

### Working with B-Tree

- **Always use cursors** for iteration
- **Check for splits** after inserts (may invalidate cursor)
- **Primary key required** on first column (INT type)
- **No duplicate keys** - check before insert
- **Delete requires primary key** in WHERE clause

### Schema Modifications

1. **Update ColumnType enum** in schema.h if adding types
2. **Modify compute_row_size()** for new type sizes
3. **Update row_get_*()** functions in util.c
4. **Add parsing** in parse_column_type()
5. **Update serialization** in catalog.c

### Testing Strategy

1. **Unit tests** for individual functions (test/)
2. **Integration testing** via SQL scripts (testsql/)
3. **Manual testing** with REPL
4. **WASM testing** via demo.html

## Code Conventions

### Style Guidelines

- **C Standard**: C11 (GNU11 on Linux)
- **Naming**:
  - Functions: `snake_case` (e.g., `table_find()`)
  - Types: `PascalCase` (e.g., `TableSchema`)
  - Enums: `UPPER_SNAKE_CASE` (e.g., `TYPE_INT`)
  - Macros: `UPPER_SNAKE_CASE` (e.g., `PAGE_SIZE`)
- **Formatting**: Google C style (use `make format`)
- **Comments**: Explain WHY, not WHAT

### Memory Management

- **No leaks**: Every `malloc()` must have corresponding `free()`
- **Global schemas**: Stored in `g_table_schemas[]` array
- **Page cache**: Managed by Pager, flushed on close
- **String buffers**: Use `sb_*()` functions, call `sb_free()`

### Error Handling

- **Return codes**: 0 for success, negative for errors
- **Enums for status**: `ExecuteResult`, `PrepareResult`, `MetaCommandResult`
- **NULL checks**: Always validate pointers before dereferencing
- **Graceful degradation**: Print errors, don't crash

### Important Constants

```c
#define PAGE_SIZE 4096              // 4KB pages
#define TABLE_MAX_PAGES 400         // Max pages in memory
#define MAX_TABLES 32               // Max tables per database
#define MAX_COLUMNS 100             // Max columns per table
#define MAX_STRING_LEN 255          // Max string column size
```

## Git Workflow

### Branch Strategy

- **Main branch**: Stable production code
- **Feature branches**: `claude/claude-md-*` format for AI work
- **Naming**: Branches must start with `claude/` and end with session ID

### Commit Guidelines

1. **Check status first**: `git status`, `git diff`
2. **Descriptive messages**: Focus on WHY, not WHAT
   - Good: "修复删除异常问题" (Fix deletion exception)
   - Bad: "update code"
3. **Atomic commits**: One logical change per commit
4. **Chinese preferred**: Recent commits use Chinese

### Push Protocol

```bash
# Always use -u flag for new branches
git push -u origin claude/claude-md-XXX

# Retry on network failure: 4 attempts with exponential backoff
# 2s, 4s, 8s, 16s between retries
```

**Important**: Branch names MUST match pattern `claude/*-<session-id>` or push fails with 403.

## Common Tasks

### Task: Add a New SQL Keyword

1. Add token in `sql_lexer.c` (e.g., `TOKEN_LIMIT`)
2. Update `get_next_token()` to recognize it
3. Modify `sql_parser.c` to parse new syntax
4. Implement in `sql_executor.c`
5. Test via REPL

### Task: Add a New Column Type

1. Add to `ColumnType` enum in `schema.h`
2. Update `parse_column_type()` in `schema.c`
3. Modify `compute_row_size()` for storage size
4. Add `row_get_<type>()` in `util.c`
5. Update JSON serialization in `mydb.c`
6. Write tests in `test_schema.c`

### Task: Fix a B-Tree Bug

1. Use `.btree` meta-command to visualize structure
2. Add debug prints in `btree.c` (check `BTREE_DEBUG` pattern)
3. Test with small dataset first
4. Verify with `select * from table` full scan
5. Check edge cases: empty tree, single node, multiple levels

### Task: Optimize a Query

1. Check if primary key equality query (fast path in `execute_select()`)
2. Consider index usage (only primary key index exists)
3. Minimize row copies (use cursors)
4. Profile with timing around `execute_select()`
5. Document limitations (no secondary indexes, no query optimizer)

### Task: Create a Pull Request

1. Ensure all tests pass: `make run-test`
2. Build successfully: `make clean && make`
3. Test WASM build: `make run_wasm`
4. Run through test SQL scripts: `./bin/mydb < test_run.sql`
5. Commit with clear message
6. Push to feature branch
7. Create PR targeting main branch

## Important Limitations

**CRITICAL** - Be aware of these when making changes:

1. **No ACID transactions** - No WAL, no rollback
2. **No concurrency** - Single-threaded, no locks
3. **No page reclamation** - Deleted rows don't free pages
4. **No node merging** - Only B-Tree splits, no merges
5. **DELETE limitations** - Must include primary key in WHERE
6. **No JOINs** - Single-table queries only
7. **No aggregates** - No COUNT, SUM, AVG, etc.
8. **No secondary indexes** - Only primary key index
9. **No constraints** - No UNIQUE, FOREIGN KEY, CHECK
10. **Fixed data types** - Only int, string, timestamp

## Troubleshooting

### Compilation Errors

- **Missing headers**: Check include paths relative to src/
- **Undefined references**: Ensure all .o files linked in Makefile
- **-DBUILDING_MYDB_LIB**: Required for library builds (no main())

### Runtime Errors

- **Segfault on insert**: Check row size vs page size limits
- **Duplicate key error**: Primary key must be unique
- **Table not found**: Use `use <table>` command first
- **Invalid column**: Check schema with first SELECT query

### WASM Issues

- **File not persisting**: Must sync IDBFS in JavaScript
- **Memory growth**: Use -s ALLOW_MEMORY_GROWTH=1
- **Async operations**: ASYNCIFY required for file I/O
- **CORS errors**: Must serve via HTTP, not file://

## Resources

- **README.md**: User documentation (bilingual Chinese/English)
- **REFACTORING.md**: Detailed refactoring notes
- **SUMMARY.md**: Refactoring completion summary
- **src/test/README.md**: Testing guide
- **src/USAGE.md**: Usage examples

## Quick Reference

### File Navigation

- **B-Tree operations**: src/impl/btree.c:1-900
- **SQL execution**: src/impl/sql_executor.c:1-800
- **Schema handling**: src/impl/schema.c:1-200
- **Catalog management**: src/impl/catalog.c:1-250
- **Main entry point**: src/main.c:1-100

### Key Functions by Use Case

- **Opening database**: `db_open()` in btree.c
- **Creating table**: `handle_create_table_ex()` in catalog.c
- **Inserting row**: `execute_insert()` in sql_executor.c
- **Querying**: `execute_select()` in sql_executor.c
- **Parsing SQL**: `prepare_statement()` in sql_executor.c
- **B-Tree insert**: `leaf_node_insert()` in btree.c
- **Page cache**: `get_page()` in pager.c

## Best Practices for AI Assistants

1. **Always read before modifying**: Use Read tool on relevant files
2. **Understand module boundaries**: Don't mix concerns across modules
3. **Test incrementally**: Build and test after each logical change
4. **Preserve compatibility**: Database file format must remain stable
5. **Document significant changes**: Update REFACTORING.md if changing architecture
6. **Follow existing patterns**: Match style and structure of surrounding code
7. **Consider limitations**: Don't promise features that conflict with current constraints
8. **Use parallel operations**: Read multiple files simultaneously when possible
9. **Commit atomically**: One logical change per commit with clear message
10. **Respect the philosophy**: Keep it simple, educational, and dependency-free

---

**Last Updated**: 2026-01-19
**Project Version**: 2.0 (Refactored)
**Database Format Version**: 2 (Catalog in Page 0)
**Maintainer**: baiyangmu/db_tutorial_new
