# Claude.md - AI Assistant Developer Guide

**Project:** MCP Server MySQL
**Version:** 2.0.2
**Last Updated:** 2025-11-17
**Purpose:** Guide for AI assistants working on this codebase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Testing Guidelines](#testing-guidelines)
6. [Common Tasks](#common-tasks)
7. [Troubleshooting](#troubleshooting)
8. [Security Considerations](#security-considerations)

---

## Project Overview

### What This Project Does

MCP Server MySQL is a Node.js server that enables Large Language Models to interact with MySQL databases through the Model Context Protocol (MCP). It provides:

- Secure SQL query execution (SELECT, INSERT, UPDATE, DELETE, DDL)
- Database schema inspection (tables, columns, relationships)
- Multi-database support
- Granular permission controls
- Multiple connection methods (TCP, Unix sockets, SSL/TLS)

### Technology Stack

- **Runtime:** Node.js v22+ (specified in .nvmrc)
- **Language:** TypeScript 5.8.3 (ES2022, NodeNext modules)
- **Database:** MySQL 5.7+ / MySQL 8.0+ / MariaDB
- **Protocol:** Model Context Protocol (MCP) SDK v1.8.0
- **Testing:** Vitest 1.6.1
- **Package Manager:** pnpm (preferred) or npm

### Key Dependencies

```json
{
  "@modelcontextprotocol/sdk": "1.8.0",    // MCP protocol
  "mysql2": "^3.14.1",                      // MySQL client
  "dotenv": "^16.5.0",                      // Config management
  "node-sql-parser": "^5.3.9"               // SQL parsing/validation
}
```

---

## Codebase Structure

### Directory Layout

```
/home/user/mcp-server-mysql/
├── index.ts                          # Main entry point (377 lines)
├── evals.ts                          # Evaluation tests
├── package.json                      # NPM configuration
├── tsconfig.json                     # TypeScript config
├── Dockerfile                        # Container definition
├── .env.dist                         # Environment template
├── .nvmrc                           # Node version (v22)
│
├── src/                             # Source code
│   ├── config/
│   │   └── index.ts                # Configuration loader
│   ├── db/
│   │   ├── index.ts                # Database operations
│   │   ├── permissions.ts          # Permission checking
│   │   └── utils.ts                # SQL parsing utilities
│   ├── types/
│   │   └── index.ts                # TypeScript types
│   └── utils/
│       └── index.ts                # Logging utilities
│
├── tests/                           # Test suite
│   ├── unit/
│   │   └── query.test.ts
│   ├── integration/
│   │   ├── mysql.test.ts
│   │   ├── socket-connection.test.ts
│   │   ├── multi-db/
│   │   └── schema-permissions/
│   └── e2e/
│       └── server.test.ts
│
├── scripts/
│   └── setup-test-db.ts            # Test DB initialization
│
└── .github/
    └── workflows/
        ├── ci.yml                   # CI/CD pipeline
        └── npm-publish.yml          # NPM publishing
```

### Key Files and Their Responsibilities

| File | Lines | Purpose | Key Functions |
|------|-------|---------|---------------|
| `index.ts` | 377 | Main server, MCP handlers | getServer(), main(), MCP tool handlers |
| `src/db/index.ts` | - | Query execution, transactions | executeQuery(), executeReadOnlyQuery(), executeWriteQuery() |
| `src/db/permissions.ts` | - | Permission validation | checkPermission(), checkSchemaPermission() |
| `src/db/utils.ts` | - | SQL parsing | extractSchemaFromQuery(), parseQuery() |
| `src/config/index.ts` | - | Config loading | loadConfig(), validateConfig() |
| `src/utils/index.ts` | - | Logging | log() |

### Architecture Patterns

1. **Lazy Initialization**
   - Server and connection pool created on-demand
   - Reduces startup overhead
   - See: `getServer()`, `getPool()` in index.ts

2. **Singleton Pattern**
   - Single connection pool instance
   - Prevents connection leaks
   - Managed via module-level variables

3. **Factory Pattern**
   - `getServer()` returns server instance
   - `getPool()` returns connection pool
   - Ensures proper initialization order

4. **Error Handling Pattern**
   ```typescript
   try {
     // Operation
   } catch (error) {
     log("error", "Context:", error);
     // Return error or throw
   } finally {
     // Always cleanup (release connections)
   }
   ```

5. **Request Handler Pattern**
   - MCP protocol handlers separated by type
   - ListResources, ReadResource, ListTools, CallTool
   - Clean separation of concerns

---

## Development Workflows

### Setting Up Development Environment

```bash
# 1. Ensure Node.js v22 is installed
node --version  # Should be v22.x

# 2. Install pnpm (preferred)
npm install -g pnpm

# 3. Install dependencies
pnpm install

# 4. Set up environment variables
cp .env.dist .env
# Edit .env with your MySQL credentials

# 5. Set up test database
pnpm setup:test:db

# 6. Run tests to verify setup
pnpm test
```

### Build Process

```bash
# TypeScript compilation
pnpm build

# Output: dist/ directory
# - Compiles to ES2022
# - NodeNext module resolution
# - Makes output executable
```

### Testing Workflow

```bash
# Run all tests (includes DB setup)
pnpm test

# Watch mode for development
pnpm test:watch

# Run specific test suites
pnpm test:unit           # Unit tests only
pnpm test:integration    # Integration tests
pnpm test:e2e           # End-to-end tests

# Coverage report
pnpm test:coverage

# Set up test database manually
pnpm setup:test:db
```

### Code Quality

```bash
# Linting
pnpm lint

# Type checking
pnpm build  # TypeScript compilation catches type errors
```

### Git Workflow

**Important:** Always develop on feature branches starting with `claude/`

```bash
# Current branch: claude/document-repo-status-01VzZu5No598GG5m3pkV2UxU

# Make changes, then commit
git add .
git commit -m "feat: description of changes"

# Push to remote (use -u for new branches)
git push -u origin claude/document-repo-status-01VzZu5No598GG5m3pkV2UxU

# For retries on network errors, use exponential backoff:
# Try 1: immediate
# Try 2: wait 2s
# Try 3: wait 4s
# Try 4: wait 8s
# Try 5: wait 16s
```

### Release Process

1. Update version in `package.json`
2. Update `CHANGELOG.md` with changes
3. Update `RELEASE.md` with release notes
4. Commit: `git commit -m "chore: bump version to X.Y.Z"`
5. Create tag: `git tag vX.Y.Z`
6. Push: `git push && git push --tags`
7. GitHub Actions will automatically publish to NPM

---

## Key Conventions

### Code Style

1. **TypeScript**
   - Use strict typing, avoid `any`
   - Define interfaces in `src/types/index.ts`
   - Use type imports: `import type { ... }`

2. **Naming Conventions**
   - Functions: camelCase (e.g., `executeQuery`)
   - Classes: PascalCase (e.g., `DatabaseConnection`)
   - Constants: UPPER_SNAKE_CASE (e.g., `MAX_POOL_SIZE`)
   - Files: kebab-case (e.g., `socket-connection.test.ts`)

3. **Error Handling**
   - Always use try-catch-finally
   - Release connections in finally blocks
   - Log errors with context
   - Return meaningful error messages

4. **Logging**
   ```typescript
   // Correct usage
   log("info", "Query executed successfully");
   log("error", "Query failed:", error);
   log("warn", "Deprecated feature used");
   log("debug", "Connection pool status:", stats);

   // AVOID: Using "error" level for non-errors
   log("error", "Starting server");  // ❌ Wrong
   log("info", "Starting server");   // ✅ Correct
   ```

5. **SQL Queries**
   - **Always use prepared statements** when possible
   - Avoid string interpolation for user input
   - Use `node-sql-parser` for validation
   - Wrap write operations in transactions

   ```typescript
   // ✅ Good: Prepared statement
   connection.execute('SELECT * FROM users WHERE id = ?', [userId]);

   // ❌ Bad: String interpolation
   connection.query(`SELECT * FROM users WHERE id = ${userId}`);
   ```

### File Organization

1. **Adding New Features**
   - Put core logic in `src/db/index.ts`
   - Put utilities in `src/db/utils.ts` or `src/utils/index.ts`
   - Add types to `src/types/index.ts`
   - Update `index.ts` for MCP tool handlers

2. **Adding Configuration**
   - Add environment variable to `.env.dist`
   - Document in README.md
   - Load in `src/config/index.ts`
   - Add validation if needed

3. **Adding Tests**
   - Unit tests in `tests/unit/`
   - Integration tests in `tests/integration/`
   - E2E tests in `tests/e2e/`
   - Use descriptive test names

### Database Conventions

1. **Connection Management**
   - Get connection from pool
   - Always release in finally block
   - Use transactions for write operations
   - Set transaction mode (READ ONLY vs READ WRITE)

2. **Query Execution**
   ```typescript
   // Read queries
   await executeReadOnlyQuery(sql, params);

   // Write queries
   await executeWriteQuery(sql, params, schema);

   // Generic (checks permissions)
   await executeQuery(sql, params);
   ```

3. **Permission Checking**
   - Check before execution
   - Schema-specific overrides global
   - Default deny for write operations
   - Allow read operations (SELECT)

### Security Conventions

1. **Input Validation**
   - Parse SQL with `node-sql-parser`
   - Validate parameters before execution
   - Sanitize error messages (no sensitive data)

2. **Permission Enforcement**
   - Check permissions before query execution
   - Use schema-specific permissions when available
   - Log permission denials
   - Return clear error messages

3. **Secrets Management**
   - Never commit `.env` files
   - Use `.env.dist` for templates
   - Mask passwords in logs
   - Use environment variables for all secrets

---

## Testing Guidelines

### Test Database Setup

The test database is automatically set up before tests run:

```sql
-- Database: mcp_test_db
-- Tables: users, posts, test_table
-- Sample data included
-- Foreign key relationships configured
```

### Writing Tests

```typescript
import { describe, it, expect, beforeAll, afterAll } from 'vitest';

describe('Feature Name', () => {
  beforeAll(async () => {
    // Setup
  });

  afterAll(async () => {
    // Cleanup
  });

  it('should do something specific', async () => {
    // Arrange
    const input = 'test';

    // Act
    const result = await functionUnderTest(input);

    // Assert
    expect(result).toBe(expected);
  });
});
```

### Test Patterns

1. **Unit Tests**
   - Mock database connections
   - Test individual functions
   - Fast execution
   - No external dependencies

2. **Integration Tests**
   - Use real database
   - Test multi-component interactions
   - Verify database state changes
   - Clean up after each test

3. **E2E Tests**
   - Full server setup
   - Test complete workflows
   - Verify MCP protocol compliance
   - Test error scenarios

### Running Tests Safely

- Tests use `safeExit()` to prevent process termination
- Test detection via `process.env.VITEST`
- Database setup continues on failure in CI
- Connections cleaned up in `afterAll` hooks

---

## Common Tasks

### Adding a New MCP Tool

1. **Define tool in index.ts:**
   ```typescript
   server.setRequestHandler(ListToolsRequestSchema, async () => ({
     tools: [
       // ... existing tools
       {
         name: "new_tool_name",
         description: "What this tool does",
         inputSchema: {
           type: "object",
           properties: {
             param1: { type: "string", description: "..." },
           },
           required: ["param1"]
         }
       }
     ]
   }));
   ```

2. **Add handler in CallTool:**
   ```typescript
   case "new_tool_name":
     try {
       const result = await newToolFunction(request.params.arguments.param1);
       return { content: [{ type: "text", text: JSON.stringify(result) }] };
     } catch (error) {
       log("error", "New tool error:", error);
       return { content: [{ type: "text", text: `Error: ${error.message}` }] };
     }
   ```

3. **Implement function in src/db/index.ts**

4. **Add tests in tests/integration/**

5. **Document in README.md**

### Adding Environment Variable

1. **Add to .env.dist:**
   ```bash
   # Description of what this does
   NEW_VARIABLE=default_value
   ```

2. **Load in src/config/index.ts:**
   ```typescript
   export const config = {
     // ... existing
     newVariable: process.env.NEW_VARIABLE || 'default',
   };
   ```

3. **Use in code:**
   ```typescript
   import { config } from './config';

   if (config.newVariable === 'value') {
     // ...
   }
   ```

4. **Document in README.md** under Configuration section

### Adding Permission Type

1. **Add environment variables to .env.dist:**
   ```bash
   ALLOW_NEW_OPERATION=false
   SCHEMA_NEW_PERMISSIONS=
   ```

2. **Update src/db/permissions.ts:**
   ```typescript
   export function checkNewPermission(schema?: string): boolean {
     // Check schema-specific first
     if (schema && config.schemaNewPermissions[schema] !== undefined) {
       return config.schemaNewPermissions[schema];
     }
     // Fall back to global
     return config.allowNewOperation;
   }
   ```

3. **Use in query execution:**
   ```typescript
   if (queryType === 'NEW' && !checkNewPermission(schema)) {
     throw new Error('NEW operations not allowed');
   }
   ```

4. **Add tests in tests/integration/schema-permissions/**

### Fixing Known Issues

#### Issue 1: Logging Level Misuse (index.ts)

**Problem:** Lines 212, 259, 268, 281, 290, 329, 363 use `log("error", ...)` for info messages

**Fix:**
```typescript
// Before
log("error", "Server starting...");

// After
log("info", "Server starting...");
```

**Files to update:** index.ts

**Test:** Verify logs are categorized correctly

#### Issue 2: SQL Injection Gap (index.ts:169)

**Problem:** String interpolation instead of prepared statement

**Fix:**
```typescript
// Before
connection.query(`USE ${database}`);

// After
connection.query('USE ??', [database]);
```

**Files to update:** index.ts

**Test:** Verify malicious database names are rejected

### Adding Rate Limiting

Environment variable exists but not implemented. Here's how to add it:

1. **Create src/utils/rate-limiter.ts:**
   ```typescript
   interface RateLimitEntry {
     count: number;
     resetAt: number;
   }

   const rateLimits = new Map<string, RateLimitEntry>();

   export function checkRateLimit(identifier: string): boolean {
     const limit = config.rateLimit;
     const now = Date.now();
     const entry = rateLimits.get(identifier);

     if (!entry || now > entry.resetAt) {
       rateLimits.set(identifier, {
         count: 1,
         resetAt: now + 60000 // 1 minute
       });
       return true;
     }

     if (entry.count >= limit) {
       return false;
     }

     entry.count++;
     return true;
   }
   ```

2. **Integrate in index.ts:**
   ```typescript
   import { checkRateLimit } from './utils/rate-limiter';

   // In query execution
   if (!checkRateLimit('connection-id')) {
     throw new Error('Rate limit exceeded');
   }
   ```

3. **Add tests:**
   - Test rate limit enforcement
   - Test reset after time window
   - Test multiple identifiers

### Adding Query Caching

Environment variable exists but not implemented. Here's how to add it:

1. **Create src/utils/cache.ts:**
   ```typescript
   interface CacheEntry {
     result: any;
     expiresAt: number;
   }

   const cache = new Map<string, CacheEntry>();

   export function getCached(key: string): any | null {
     const entry = cache.get(key);
     if (!entry || Date.now() > entry.expiresAt) {
       cache.delete(key);
       return null;
     }
     return entry.result;
   }

   export function setCache(key: string, result: any): void {
     cache.set(key, {
       result,
       expiresAt: Date.now() + config.cacheTTL
     });
   }

   export function generateCacheKey(sql: string, params: any[]): string {
     return `${sql}:${JSON.stringify(params)}`;
   }
   ```

2. **Integrate in src/db/index.ts:**
   ```typescript
   import { getCached, setCache, generateCacheKey } from '../utils/cache';

   export async function executeReadOnlyQuery(sql: string, params: any[]) {
     const cacheKey = generateCacheKey(sql, params);
     const cached = getCached(cacheKey);
     if (cached) {
       log("debug", "Cache hit for query");
       return cached;
     }

     const result = await connection.execute(sql, params);
     setCache(cacheKey, result);
     return result;
   }
   ```

3. **Add cache invalidation** for write operations

4. **Add tests:**
   - Test cache hit/miss
   - Test TTL expiration
   - Test invalidation on writes

---

## Troubleshooting

### Common Development Issues

#### TypeScript Compilation Errors

```bash
# Clear dist directory
rm -rf dist/

# Rebuild
pnpm build

# Check for type errors
pnpm tsc --noEmit
```

#### Test Database Connection Failures

```bash
# Verify MySQL is running
mysql -u root -p -e "SELECT 1"

# Check .env configuration
cat .env

# Reset test database
pnpm setup:test:db

# Test connection manually
mysql -u ${MYSQL_USER} -p${MYSQL_PASS} -h ${MYSQL_HOST} -P ${MYSQL_PORT}
```

#### Port Already in Use

```bash
# Find process using port
lsof -i :3306

# Kill process
kill -9 <PID>
```

#### Permission Denied Errors

Check that:
1. MySQL user has proper grants
2. Environment variables set correct permissions
3. Schema-specific permissions don't override unexpectedly

### Debug Logging

```bash
# Enable logging
export ENABLE_LOGGING=true

# Set log level
export MYSQL_LOG_LEVEL=debug

# Run with verbose output
pnpm run dev
```

### CI/CD Issues

#### Tests Failing in CI

1. Check MySQL service container is running
2. Verify environment variables in workflow
3. Check test database setup script succeeds
4. Review CI logs for connection errors

#### NPM Publish Failures

1. Verify NPM_TOKEN secret is set
2. Check version number is incremented
3. Ensure build succeeds before publish
4. Review npm registry status

---

## Security Considerations

### When Writing Code

1. **Always use prepared statements:**
   ```typescript
   // ✅ Safe
   connection.execute('SELECT * FROM users WHERE id = ?', [userId]);

   // ❌ Dangerous
   connection.query(`SELECT * FROM users WHERE id = ${userId}`);
   ```

2. **Validate all inputs:**
   ```typescript
   const parsed = parser.astify(sql);
   if (!parsed) {
     throw new Error('Invalid SQL');
   }
   ```

3. **Check permissions before execution:**
   ```typescript
   if (isWriteQuery && !hasPermission) {
     throw new Error('Operation not permitted');
   }
   ```

4. **Use transactions for write operations:**
   ```typescript
   await connection.beginTransaction();
   try {
     await connection.execute(sql, params);
     await connection.commit();
   } catch (error) {
     await connection.rollback();
     throw error;
   }
   ```

5. **Never log sensitive data:**
   ```typescript
   // ❌ Bad
   log("info", "Password:", password);

   // ✅ Good
   log("info", "Authentication attempted for user:", username);
   ```

### Security Review Checklist

Before submitting code:

- [ ] All SQL uses prepared statements or proper escaping
- [ ] Input validation in place
- [ ] Permission checks before sensitive operations
- [ ] Transactions used for write operations
- [ ] Error messages don't leak sensitive information
- [ ] No secrets in code or logs
- [ ] Rate limiting considered
- [ ] Query complexity bounded

### Known Security Considerations

1. **Default Deny:** Write operations denied by default
2. **Transaction Isolation:** All queries wrapped in transactions
3. **SQL Parsing:** node-sql-parser validates all queries
4. **Connection Pooling:** Limits concurrent connections
5. **SSL/TLS:** Optional encrypted connections supported

### Reporting Security Issues

1. Do NOT open public GitHub issues
2. Email maintainer directly (see package.json)
3. Provide detailed reproduction steps
4. Allow reasonable time for fix before disclosure

---

## AI Assistant Guidelines

### When Working on This Codebase

1. **Always read files before editing:**
   - Use Read tool before Edit/Write
   - Understand context and existing patterns
   - Match existing code style

2. **Follow the test-driven workflow:**
   - Write/update tests first
   - Run tests to verify changes
   - Ensure all tests pass before committing

3. **Check for related changes:**
   - Update documentation (README, CHANGELOG)
   - Update environment templates (.env.dist)
   - Update TypeScript types if needed

4. **Security first:**
   - Review security implications
   - Use prepared statements
   - Validate inputs
   - Check permissions

5. **Maintain backward compatibility:**
   - Don't break existing APIs
   - Use feature flags for new behavior
   - Document breaking changes in CHANGELOG

6. **Git best practices:**
   - Work on feature branches (claude/*)
   - Write descriptive commit messages
   - Push to correct branch with -u flag
   - Retry network failures with backoff

### Commit Message Conventions

```bash
# Format: <type>: <description>

# Types:
feat:     # New feature
fix:      # Bug fix
docs:     # Documentation only
style:    # Formatting, no code change
refactor: # Code restructuring
test:     # Adding/updating tests
chore:    # Maintenance tasks

# Examples:
git commit -m "feat: implement query rate limiting"
git commit -m "fix: correct logging levels for non-error messages"
git commit -m "docs: update README with caching examples"
git commit -m "test: add integration tests for multi-DB permissions"
```

### Code Review Self-Checklist

Before considering work complete:

- [ ] Code follows existing patterns and style
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] No security vulnerabilities introduced
- [ ] Error handling in place
- [ ] Logging at appropriate levels
- [ ] TypeScript types defined
- [ ] Environment variables documented
- [ ] Backward compatible or breaking change documented
- [ ] CHANGELOG.md updated
- [ ] Committed with clear message
- [ ] Pushed to correct branch

### Understanding MCP Protocol

The server implements these MCP handlers:

1. **ListResources:** Returns list of available database resources
2. **ReadResource:** Fetches specific resource (schema info)
3. **ListTools:** Returns available tools (query, schema operations)
4. **CallTool:** Executes tool requests from LLM

When adding features, consider which MCP handler needs updates.

### Common Pitfall Avoidance

1. **Don't skip connection cleanup:**
   ```typescript
   const connection = await pool.getConnection();
   try {
     // ... operations
   } finally {
     connection.release(); // Always release
   }
   ```

2. **Don't use error level for info:**
   ```typescript
   log("error", "Starting..."); // ❌ Wrong
   log("info", "Starting...");  // ✅ Correct
   ```

3. **Don't forget transaction management:**
   ```typescript
   // For writes, always use transactions
   await connection.beginTransaction();
   // ... execute
   await connection.commit(); // or rollback on error
   ```

4. **Don't hardcode configuration:**
   ```typescript
   const poolSize = 10; // ❌ Wrong
   const poolSize = config.poolSize; // ✅ Correct
   ```

5. **Don't expose sensitive info in errors:**
   ```typescript
   throw new Error(`Failed to connect: ${password}`); // ❌ Wrong
   throw new Error('Failed to connect to database'); // ✅ Correct
   ```

---

## Quick Reference

### Important File Locations

| Purpose | Path |
|---------|------|
| Main entry point | `/home/user/mcp-server-mysql/index.ts` |
| Configuration | `/home/user/mcp-server-mysql/src/config/index.ts` |
| Database operations | `/home/user/mcp-server-mysql/src/db/index.ts` |
| Permissions | `/home/user/mcp-server-mysql/src/db/permissions.ts` |
| SQL utilities | `/home/user/mcp-server-mysql/src/db/utils.ts` |
| Types | `/home/user/mcp-server-mysql/src/types/index.ts` |
| Logging | `/home/user/mcp-server-mysql/src/utils/index.ts` |
| Test setup | `/home/user/mcp-server-mysql/scripts/setup-test-db.ts` |

### Common Commands

```bash
# Development
pnpm install              # Install dependencies
pnpm build               # Build TypeScript
pnpm test                # Run all tests
pnpm test:watch          # Watch mode
pnpm lint                # Run linter

# Testing
pnpm test:unit           # Unit tests only
pnpm test:integration    # Integration tests
pnpm test:e2e           # E2E tests
pnpm setup:test:db       # Setup test database

# Running
pnpm start               # Run built server
pnpm dev                 # Development mode

# Maintenance
pnpm clean               # Clean build artifacts
pnpm typecheck           # Type checking only
```

### Environment Variables Quick Reference

```bash
# Connection (required)
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASS=password
MYSQL_DB=               # Empty = multi-DB mode

# Security (default: deny all writes)
ALLOW_INSERT_OPERATION=false
ALLOW_UPDATE_OPERATION=false
ALLOW_DELETE_OPERATION=false
ALLOW_DDL_OPERATION=false

# Schema permissions (override global)
SCHEMA_INSERT_PERMISSIONS=db1:true,db2:false
SCHEMA_UPDATE_PERMISSIONS=db1:true
SCHEMA_DELETE_PERMISSIONS=db1:true
SCHEMA_DDL_PERMISSIONS=db1:false

# Performance
MYSQL_POOL_SIZE=10
MYSQL_QUERY_TIMEOUT=30000

# Monitoring
ENABLE_LOGGING=false
MYSQL_LOG_LEVEL=info

# Features (documented but not yet implemented)
MYSQL_RATE_LIMIT=100              # TODO: Implement
MYSQL_CACHE_TTL=60000             # TODO: Implement
MYSQL_METRICS_ENABLED=false       # TODO: Implement
MYSQL_MAX_QUERY_COMPLEXITY=1000   # TODO: Implement
```

### Key Functions Reference

```typescript
// Main server (index.ts)
getServer(): Server             // Get MCP server instance
getPool(): Pool                 // Get MySQL connection pool
main(): Promise<void>           // Start server

// Database operations (src/db/index.ts)
executeQuery(sql, params): Promise<any>
executeReadOnlyQuery(sql, params): Promise<any>
executeWriteQuery(sql, params, schema?): Promise<any>

// Permissions (src/db/permissions.ts)
checkPermission(operation, schema?): boolean
checkSchemaPermission(operation, schema): boolean

// SQL utilities (src/db/utils.ts)
parseQuery(sql): AST | null
extractSchemaFromQuery(sql): string | null

// Logging (src/utils/index.ts)
log(level: "info"|"warn"|"error"|"debug", ...args): void
```

---

## Additional Resources

- **Main Documentation:** README.md
- **Multi-DB Guide:** README-MULTI-DB.md
- **Version History:** CHANGELOG.md
- **Release Notes:** RELEASE.md
- **Status Report:** UPDATES.md (this was just created)
- **MCP Protocol:** https://modelcontextprotocol.io
- **mysql2 Docs:** https://github.com/sidorares/node-mysql2
- **node-sql-parser:** https://github.com/taozhi8833998/node-sql-parser

---

**Last Updated:** 2025-11-17
**Maintainer:** Ben Borla (@benborla29)
**License:** MIT

For questions or issues, please open a GitHub issue or contact the maintainer.
