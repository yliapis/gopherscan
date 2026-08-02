# gopherscan - Specification

## Overview

`gopherscan` is a command-line tool that enables users to scan, filter, and transform data from various sources using SQL queries. It provides a unified interface for querying structured data and outputting results in multiple formats.

## Core Concept

The tool treats any data source as a queryable table, allowing users to:
- Read data from various input formats (CSV, JSON, etc.)
- Apply SQL queries to filter, transform, and aggregate data
- Output results in a specified format (JSON, CSV, table, etc.)

## Use Cases

- Quick data exploration and filtering
- Data format conversion (CSV → JSON, JSON → CSV, etc.)
- Ad-hoc data analysis without setting up a database
- ETL pipelines and data transformation
- Log analysis and filtering

## Command-Line Interface

### Basic Syntax

```bash
gopherscan [OPTIONS] --input <FILE> --query <SQL> --output <FORMAT>
```

### Options

| Option | Short | Description | Required | Default |
|--------|-------|-------------|----------|---------|
| `--input` | `-i` | Input file path | Yes | - |
| `--query` | `-q` | SQL query to execute | Yes | - |
| `--output` | `-o` | Output format | No | `table` |
| `--input-format` | `-f` | Input format (auto-detected if not specified) | No | Auto |
| `--output-file` | `-w` | Write output to file instead of stdout | No | stdout |
| `--verbose` | `-v` | Verbose logging | No | `false` |

## Input Formats

### CSV (Phase 1)

The primary initial format. Features:
- Auto-detect or specify delimiter
- Header row detection/specification
- Type inference for columns
- Handle quoted fields with embedded delimiters

**Example:**

```csv
id,name,age,city
1,Alice,30,NYC
2,Bob,25,LA
3,Charlie,35,Chicago
```

### Future Input Formats (Phase 2+)

- JSON (array of objects)
- JSONL (JSON Lines)
- TSV (Tab-separated values)
- Parquet
- Excel (XLSX)
- SQLite databases
- Remote URLs

## SQL Query Support

### Table Reference

Input data is automatically available as a table named `data`.

**Example:**

```sql
SELECT name, age FROM data WHERE age > 25
```

### Supported SQL Features

**Phase 1 (MVP):**
- `SELECT` with column selection and wildcards (*)
- `WHERE` clause with basic conditions
  - Comparison operators: `=`, `!=`, `<`, `>`, `<=`, `>=`
  - Logical operators: `AND`, `OR`, `NOT`
  - String matching: `LIKE`, `IN`
- `ORDER BY` (ASC/DESC)
- `LIMIT` and `OFFSET`

**Phase 2:**
- Aggregate functions: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`
- `GROUP BY` and `HAVING`
- String functions: `UPPER`, `LOWER`, `TRIM`, `CONCAT`, `SUBSTRING`
- Date/time functions
- `JOIN` operations (when multiple inputs supported)
- `DISTINCT`

**Phase 3:**
- Window functions
- CTEs (Common Table Expressions)
- Subqueries
- Complex expressions

## Output Formats

### Supported Formats

| Format | Identifier | Description |
|--------|-----------|-------------|
| Table | `table` | ASCII table for terminal display |
| CSV | `csv` | Comma-separated values |
| JSON | `json` | JSON array of objects |
| JSON Lines | `jsonl` | One JSON object per line |
| TSV | `tsv` | Tab-separated values |

### Table Format (Default)

Pretty-printed ASCII table suitable for terminal display:

```
+----+---------+-----+---------+
| id | name    | age | city    |
+----+---------+-----+---------+
| 1  | Alice   | 30  | NYC     |
| 2  | Bob     | 25  | LA      |
| 3  | Charlie | 35  | Chicago |
+----+---------+-----+---------+
```

### CSV Format

Standard CSV output with headers:

```csv
id,name,age,city
1,Alice,30,NYC
2,Bob,25,LA
3,Charlie,35,Chicago
```

### JSON Format

Array of objects (optionally pretty-printed):

```json
[
  {"id": 1, "name": "Alice", "age": 30, "city": "NYC"},
  {"id": 2, "name": "Bob", "age": 25, "city": "LA"},
  {"id": 3, "name": "Charlie", "age": 35, "city": "Chicago"}
]
```

### JSON Lines Format

One JSON object per line:

```jsonl
{"id": 1, "name": "Alice", "age": 30, "city": "NYC"}
{"id": 2, "name": "Bob", "age": 25, "city": "LA"}
{"id": 3, "name": "Charlie", "age": 35, "city": "Chicago"}
```

## Usage Examples

### Example 1: Basic Filtering

```bash
gopherscan -i users.csv -q "SELECT * FROM data WHERE age > 25"
```

Output (table format by default):

```
+----+---------+-----+---------+
| id | name    | age | city    |
+----+---------+-----+---------+
| 1  | Alice   | 30  | NYC     |
| 3  | Charlie | 35  | Chicago |
+----+---------+-----+---------+
```

### Example 2: Column Selection and Sorting

```bash
gopherscan -i users.csv \
  -q "SELECT name, city FROM data ORDER BY name" \
  -o json
```

Output:

```json
[{"name": "Alice", "city": "NYC"}, {"name": "Bob", "city": "LA"}, {"name": "Charlie", "city": "Chicago"}]
```

### Example 3: Format Conversion

Convert CSV to JSON:

```bash
gopherscan -i data.csv \
  -q "SELECT * FROM data" \
  -o json \
  -w output.json \
  --pretty
```

### Example 4: Data Aggregation (Phase 2)

```bash
gopherscan -i sales.csv \
  -q "SELECT region, COUNT(*) as count, SUM(amount) as total 
      FROM data 
      GROUP BY region 
      ORDER BY total DESC"
```

### Example 5: Complex Filtering

```bash
gopherscan -i logs.csv \
  -q "SELECT * FROM data 
      WHERE level = 'ERROR' 
      AND timestamp > '2025-01-01' 
      ORDER BY timestamp DESC 
      LIMIT 10"
```

### Example 6: String Matching

```bash
gopherscan -i products.csv \
  -q "SELECT * FROM data 
      WHERE name LIKE '%phone%' 
      AND price < 1000"
```

## Architecture

### High-Level Design

```
┌─────────────┐
│   CLI       │  Parse arguments
└─────┬───────┘
      │
┌─────▼───────┐
│   Reader    │  Detect format, read input
└─────┬───────┘
      │
┌─────▼───────┐
│   Parser    │  Parse data into structured format
└─────┬───────┘
      │
┌─────▼───────┐
│   Engine    │  Execute SQL query
└─────┬───────┘
      │
┌─────▼───────┐
│  Formatter  │  Format output
└─────┬───────┘
      │
┌─────▼───────┐
│   Writer    │  Write to stdout or file
└─────────────┘
```

### Components

#### 1. CLI Parser
- Parse command-line arguments
- Validate inputs
- Display help and usage information

#### 2. Input Reader
- Auto-detect input format or use specified format
- Read file from disk or stdin
- Handle different character encodings

#### 3. Data Parser
- Parse input data based on format
- Infer data types for columns
- Handle CSV peculiarities (quotes, delimiters, escaping)

#### 4. SQL Engine
- Parse SQL query
- Validate query against available columns
- Execute query on in-memory data structure
- Return filtered/transformed results

#### 5. Output Formatter
- Format results according to specified output format
- Handle formatting options (pretty-printing, delimiters, etc.)

#### 6. Output Writer
- Write formatted output to stdout or file
- Handle file I/O errors gracefully

## Error Handling

### Input Errors
- File not found
- Invalid file format
- Malformed data
- Encoding issues

### Query Errors
- SQL syntax errors
- Invalid column references
- Type mismatches

### Output Errors
- Unable to write to output file
- Disk space issues

All errors should provide clear, actionable error messages.

## Performance Considerations

### Phase 1 (MVP)
- In-memory processing
- Suitable for datasets up to ~1GB
- Single-threaded execution

### Phase 2 (Optimization)
- Streaming processing for large files
- Lazy evaluation where possible
- Parallel processing for certain operations
- Memory-mapped file access

### Phase 3 (Advanced)
- Distributed processing for very large datasets
- Query optimization
- Caching and indexing

## Implementation Technology

**Recommended Stack:**
- **Language:** Go (aligns with "gopher" in the name, great for CLI tools)
- **SQL Engine:** Embedded SQL library (e.g., go-sqlite3 with in-memory DB, or custom SQL parser)
- **CSV Parser:** encoding/csv (standard library) or third-party for advanced features
- **CLI Framework:** cobra or urfave/cli
- **Testing:** Go standard testing + testify

**Alternative:**
- **Language:** Rust (performance-focused, excellent error handling)
- **SQL Engine:** polars or datafusion

## Development Phases

### Phase 1: MVP
- CSV input only
- Basic SQL (SELECT, WHERE, ORDER BY, LIMIT)
- Table and CSV output
- Core CLI interface

### Phase 2: Enhanced Features
- JSON input/output
- Aggregate functions and GROUP BY
- More output formats
- Better error messages

### Phase 3: Advanced Capabilities
- Multiple input formats
- Complex SQL features
- Performance optimizations
- Streaming for large files

### Phase 4: Enterprise Features
- Remote data sources (HTTP, S3)
- Database inputs (PostgreSQL, MySQL)
- JOIN operations
- Configuration files
- Plugin system

## Testing Strategy

### Unit Tests
- Test each component independently
- Parser tests with various edge cases
- SQL engine tests with different queries
- Formatter tests for each output format

### Integration Tests
- End-to-end CLI tests
- Real-world data examples
- Performance benchmarks

### Test Data
- Small sample files for quick testing
- Large files for performance testing
- Edge cases (empty files, single row, special characters)

## Security Considerations

- Validate file paths to prevent directory traversal
- Limit query complexity to prevent DoS
- Set memory limits for large file processing
- Sanitize SQL input (though risk is low since no external DB)

## Documentation

### User Documentation
- README with quick start
- Man page for CLI reference
- Examples gallery
- FAQ

### Developer Documentation
- Architecture overview
- Component documentation
- Contributing guide
- API reference (if library mode is added)

## Future Enhancements

- Interactive mode (REPL)
- Configuration file support (~/.gopherscan.yaml)
- Multiple input files with JOIN support
- Data source plugins
- Output templates (custom formatting)
- Statistics and profiling mode
- Integration with other tools (pipe-friendly)
- Web UI for visual query building
- Library mode (use as Go package)

## Success Metrics

- Processing speed (rows per second)
- Memory efficiency
- Query success rate
- User adoption
- Community contributions

---

## Appendix: Example Workflows

### Data Science Workflow

```bash
# 1. Explore data
gopherscan -i raw_data.csv -q "SELECT * FROM data LIMIT 10"

# 2. Filter and clean
gopherscan -i raw_data.csv \
  -q "SELECT id, name, age FROM data WHERE age IS NOT NULL" \
  -o csv -w clean_data.csv

# 3. Convert for analysis
gopherscan -i clean_data.csv \
  -q "SELECT * FROM data" \
  -o json -w data.json --pretty
```

### Log Analysis Workflow

```bash
# Filter error logs
gopherscan -i app.log.csv \
  -q "SELECT timestamp, message FROM data 
      WHERE level = 'ERROR' 
      ORDER BY timestamp DESC" \
  -o table

# Count errors by type
gopherscan -i app.log.csv \
  -q "SELECT error_type, COUNT(*) as count 
      FROM data 
      WHERE level = 'ERROR' 
      GROUP BY error_type 
      ORDER BY count DESC"
```

### ETL Pipeline

```bash
# Extract, transform, and load in one command
gopherscan -i source.csv \
  -q "SELECT 
        id,
        UPPER(name) as name,
        age * 12 as age_in_months,
        'processed' as status
      FROM data 
      WHERE active = true" \
  -o json -w output.json
```

