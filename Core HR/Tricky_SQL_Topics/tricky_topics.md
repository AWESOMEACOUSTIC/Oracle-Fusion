# Oracle SQL — Tricky Topics Study Guide

## How to use this guide

This guide covers the Oracle SQL topics that most often catch people out in assessments and interviews. Your four topics come first, then eight related traps. Each section explains the idea, shows syntax and runnable examples, and ends with the traps examiners like to test. A one-page cheat sheet and 20 practice questions are at the end.

Examples use the standard Oracle HR schema (`employees`, `departments`), so you can run most of them as written.

| # | Topic | Why it trips people up |
| --- | --- | --- |
| 1 | ESCAPE with LIKE | `_` and `%` are wildcards, so matching them literally needs an escape character |
| 2 | DECODE vs CASE | They handle NULL differently, and DECODE can silently change the return datatype |
| 3 | Regular expressions | Five functions with different argument orders, and partial matches are easy to miss |
| 4 | ROWID vs ROWNUM | `ROWNUM = 2` returns no rows, and ROWNUM is assigned before ORDER BY |
| 5 | NULL handling | NOT IN with a NULL returns nothing, and `''` is NULL in Oracle |
| 6 | Strings | CHAR padding, q-quotes, and TRANSLATE vs REPLACE |
| 7 | Dates | Hidden time parts, NLS-dependent conversion, and ADD\_MONTHS month-end rules |
| 8 | Classic "X vs Y" pairs | Set operators, DELETE/TRUNCATE/DROP, WHERE/HAVING, COUNT variants, ANY/ALL |
| 9 | Pseudocolumns and sequences | DUAL, LEVEL and CONNECT BY, NEXTVAL/CURRVAL rules |

## 1. ESCAPE with LIKE

Use `ESCAPE` when you need LIKE to match a literal `%` or `_` instead of treating it as a wildcard.

**The two LIKE wildcards**

| Wildcard | Matches | Example | Matches values like |
| --- | --- | --- | --- |
| `%` | Any run of characters, including none | `'S%'` | `S`, `Smith`, `Sales` |
| `_` | Exactly one character | `'_a%'` | `Ram`, `Kavya` (a is 2nd) |

**Syntax**

```sql
column LIKE 'pattern' ESCAPE 'c'   -- c = any single character you choose
```

The character right after the escape character is treated as plain text.

**Example 1: job IDs that really start with "SA\_"**

```sql
-- Wrong: '_' is a wildcard, so this also matches 'SAX', 'SA1', ...
SELECT job_id FROM employees WHERE job_id LIKE 'SA_%';

-- Right: '\_' means a literal underscore
SELECT job_id FROM employees WHERE job_id LIKE 'SA\_%' ESCAPE '\';
```

**Example 2: values containing a literal percent sign**

```sql
SELECT promo_text FROM promotions
WHERE  promo_text LIKE '%50#%%' ESCAPE '#';   -- finds 'Flat 50% off'
```

Read `'%50#%%'` as: `%` (anything), `50`, `#%` (a real %), `%` (anything).

**Example 3: matching the escape character itself**

```sql
-- Paths containing a backslash: escape the escape
SELECT file_path FROM files WHERE file_path LIKE '%\\%' ESCAPE '\';
```

**Traps**

- The escape value must be exactly one character, or you get ORA-01425.
- The escape character must be followed by `%`, `_` or itself, or you get ORA-01424.
- `LIKE '%'` does not match NULL. Rows with NULL in that column are never returned.
- LIKE is case-sensitive. Use `UPPER(col) LIKE 'SA\_%' ESCAPE '\'` or `REGEXP_LIKE(..., 'i')` for case-insensitive matching.
- A leading `%` (`LIKE '%abc'`) cannot use a normal B-tree index range scan, so it is slow on big tables.
- Alternatives without ESCAPE: `INSTR(col, '_') > 0` or `REGEXP_LIKE(col, '_')`. In a regex, `_` is not special.

## 2. DECODE vs CASE

Both give you if-then-else logic inside SQL. Prefer CASE: it is ANSI standard, handles ranges and conditions, and works in PL/SQL. DECODE is Oracle-only and checks equality only.

**DECODE syntax**

```sql
DECODE(expr, search1, result1,
             search2, result2,
             ...,
             default)      -- default is optional; without it, no match returns NULL
```

**CASE has two forms**

```sql
-- Simple CASE: compares one expression with values (like DECODE)
CASE department_id
  WHEN 10 THEN 'Admin'
  WHEN 20 THEN 'Marketing'
  ELSE 'Other'
END

-- Searched CASE: any condition, including ranges
CASE
  WHEN salary >= 15000 THEN 'High'
  WHEN salary >= 8000  THEN 'Medium'
  ELSE 'Low'
END
```

**The same logic, three ways**

```sql
SELECT last_name,
       DECODE(department_id, 10, 'Admin', 20, 'Marketing', 'Other') AS d_decode,
       CASE department_id WHEN 10 THEN 'Admin'
                          WHEN 20 THEN 'Marketing'
                          ELSE 'Other' END                         AS d_simple_case,
       CASE WHEN department_id = 10 THEN 'Admin'
            WHEN department_id = 20 THEN 'Marketing'
            ELSE 'Other' END                                       AS d_searched_case
FROM   employees;
```

**Ranges with DECODE need a trick**

```sql
-- SIGN returns -1, 0 or 1
DECODE(SIGN(salary - 10000), 1, 'Above 10k', 0, 'Exactly 10k', 'Below 10k')

-- The CASE version is far clearer
CASE WHEN salary > 10000 THEN 'Above 10k'
     WHEN salary = 10000 THEN 'Exactly 10k'
     ELSE 'Below 10k' END
```

**Comparison**

| Point | DECODE | CASE |
| --- | --- | --- |
| Standard | Oracle-only function | ANSI SQL expression |
| Comparison type | Equality only | Simple CASE: equality. Searched CASE: any condition (`>`, `BETWEEN`, `LIKE`, `IN`, `IS NULL`...) |
| NULL vs NULL | Treated as a match: `DECODE(NULL, NULL, 'Y', 'N')` returns `'Y'` | Simple CASE never matches NULL: `CASE NULL WHEN NULL THEN 'Y' ELSE 'N' END` returns `'N'`. Use `WHEN x IS NULL` |
| Return datatype | Takes the type of the first result. If that is NULL or CHAR, returns VARCHAR2 | All results must be compatible, or ORA-00932 |
| In PL/SQL | Only inside a SQL statement (`x := DECODE(...)` gives PLS-00204) | Usable directly: `x := CASE ... END;` |
| Evaluation | Short-circuits | Short-circuits |
| Max arguments | 255 | Much higher (65,535) |
| Readability | Gets cryptic quickly | Self-explanatory |

**Traps**

- DECODE's NULL behaviour is the most-asked question. DECODE matches NULL to NULL. Simple CASE does not, because it uses `=`.
- Datatype trap: `DECODE(x, 1, NULL, 2, 100)` returns VARCHAR2, because the first result is NULL. `ORDER BY` on it then sorts as text, so `'100'` sorts before `'20'`.
- CASE with mismatched types fails: `CASE WHEN x = 1 THEN 'A' ELSE 0 END` gives ORA-00932.
- If no WHEN matches and there is no ELSE, CASE returns NULL, just like DECODE with no default.
- `END` closes a CASE expression in SQL. In PL/SQL, the CASE *statement* (not the expression) closes with `END CASE;`.

## 3. Regular expressions

Oracle has five regex tools: one condition (`REGEXP_LIKE`) and four functions. Learn the argument order once, because it is shared across all of them.

| Function | Does | Returns | Full signature |
| --- | --- | --- | --- |
| `REGEXP_LIKE` | Tests for a match (a condition, used in WHERE, CASE WHEN, CHECK) | TRUE/FALSE | `(source, pattern [, match_param])` |
| `REGEXP_SUBSTR` | Extracts the matched text | String | `(source, pattern [, position [, occurrence [, match_param [, subexpr]]]])` |
| `REGEXP_INSTR` | Finds where the match is | Number (0 if none) | `(source, pattern [, position [, occurrence [, return_opt [, match_param [, subexpr]]]]])` |
| `REGEXP_REPLACE` | Replaces matches | String | `(source, pattern [, replace_str [, position [, occurrence [, match_param]]]])` |
| `REGEXP_COUNT` | Counts matches | Number | `(source, pattern [, position [, match_param]])` |

Defaults: `position` = 1, `occurrence` = 1 (for REGEXP\_REPLACE, 0 = replace all, which is the default). `return_opt` 0 gives the start position, 1 gives the position after the match.

**match\_param flags**: `'i'` case-insensitive · `'c'` case-sensitive (default) · `'n'` lets `.` match newline · `'m'` multiline, so `^` and `$` work per line · `'x'` ignores whitespace in the pattern.

**Metacharacter cheat sheet**

| Symbol | Meaning | Example | Matches |
| --- | --- | --- | --- |
| `.` | Any one character | `a.c` | `abc`, `a9c` |
| `*` | 0 or more of previous | `ab*c` | `ac`, `abbbc` |
| `+` | 1 or more | `ab+c` | `abc`, `abbc` |
| `?` | 0 or 1 | `colou?r` | `color`, `colour` |
| `{n}` `{n,}` `{n,m}` | Exactly n / at least n / n to m | `\d{6}` | a 6-digit PIN |
| `^` `$` | Start / end of string | `^A.*z$` | starts with A, ends with z |
| `[abc]` `[^abc]` | One of / none of | `[^0-9]` | any non-digit |
| `[a-z]` | Range | `[A-Z]{2}` | `KA`, `TN` |
| `\|` | OR | `cat\|dog` | `cat` or `dog` |
| `( )` | Group / subexpression | `(ab)+` | `abab` |
| `\1` ... `\9` | Back-reference to group n | `(\w)\1` | `ll`, `ss` |
| `\d` `\w` `\s` | Digit / word char / whitespace | `\w+` | `Aditya_1` |
| `\D` `\W` `\S` | The opposites | `\D` | any non-digit |
| `[[:digit:]]` `[[:alpha:]]` `[[:alnum:]]` `[[:space:]]` `[[:upper:]]` `[[:lower:]]` `[[:punct:]]` | POSIX classes, always inside an extra `[ ]` | `[[:digit:]]+` | `2026` |

**Worked examples**

```sql
-- 1. Names starting with a vowel, any case
SELECT first_name FROM employees
WHERE  REGEXP_LIKE(first_name, '^[aeiou]', 'i');

-- 2. Validate an email format (anchored at both ends)
SELECT email FROM users
WHERE  NOT REGEXP_LIKE(email, '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$');

-- 3. Keep only digits from a phone number
SELECT REGEXP_REPLACE('+91 (98765) 43-210', '[^0-9]', '') FROM dual;   -- 919876543210

-- 4. Extract the domain using a subexpression (last argument = group 1)
SELECT REGEXP_SUBSTR('aesh@cognizant.com', '@(.+)$', 1, 1, NULL, 1) FROM dual;  -- cognizant.com

-- 5. Swap "Last, First" to "First Last" with back-references
SELECT REGEXP_REPLACE('Panigrahy, Aditya', '(\w+), (\w+)', '\2 \1') FROM dual; -- Aditya Panigrahy

-- 6. Collapse repeated spaces
SELECT REGEXP_REPLACE('too    many   spaces', ' {2,}', ' ') FROM dual;

-- 7. Count occurrences
SELECT REGEXP_COUNT('banana', 'a') FROM dual;      -- 3

-- 8. Position of the 2nd digit run
SELECT REGEXP_INSTR('ab12cd345', '[0-9]+', 1, 2) FROM dual;   -- 7

-- 9. Split a comma-separated string into rows
SELECT REGEXP_SUBSTR('red,green,blue', '[^,]+', 1, LEVEL) AS color
FROM   dual
CONNECT BY LEVEL <= REGEXP_COUNT('red,green,blue', ',') + 1;
```

**Traps**

- Regex matches anywhere unless anchored. `REGEXP_LIKE('abc123', '[0-9]')` is TRUE. To mean "only digits" write `'^[0-9]+$'`.
- REGEXP\_LIKE is a condition, not a value. Use it in WHERE, `CASE WHEN REGEXP_LIKE(...) THEN`, or a CHECK constraint.
- POSIX classes need double brackets: `[[:digit:]]`, not `[:digit:]`.
- The `'[^,]+'` split skips empty items, so `'a,,c'` gives 2 rows. To keep blanks: `REGEXP_SUBSTR(str, '([^,]*)(,|$)', 1, LEVEL, NULL, 1)`.
- `_` and `%` mean nothing special in a regex. Their regex equivalents are `.` and `.*`.
- To match a literal `.`, `*`, `(` or `$`, escape it: `\.`, `\*`, `\(`, `\$`.
- Regex is slower than LIKE and cannot use a normal index. Use LIKE when a simple pattern does the job.

## 4. ROWID vs ROWNUM (and Top-N queries)

ROWID is a row's permanent physical address on disk. ROWNUM is a temporary serial number that a query gives rows as it returns them. The ROW\_NUMBER() analytic function and FETCH FIRST are the modern, safer ways to do what people usually try with ROWNUM.

| Point | ROWID | ROWNUM | ROW\_NUMBER() |
| --- | --- | --- | --- |
| What it is | Physical address of the row | Order a row was fetched in this query | Analytic function you define |
| Stored in table? | No (pseudocolumn), but fixed for the row | No, recalculated every query | No |
| Value looks like | `AAAR3sAAEAAAACXAAA` (18 chars) | 1, 2, 3, ... | 1, 2, 3, ... per partition |
| Assigned | When the row is stored | After WHERE, before ORDER BY | After ORDER BY in its OVER clause |
| Can change? | Yes, if the row physically moves | Changes with every query | Depends on the ORDER BY |
| Main use | Fastest single-row access, deleting duplicates | Limiting rows (old style) | Top-N, pagination, dedup per group |

**ROWID in detail**

The 18-character extended ROWID encodes `OOOOOO FFF BBBBBB RRR`: data object number, relative file number, block number and row slot. It is the fastest way to reach a single row. A ROWID changes when the row physically moves, for example after `ALTER TABLE ... MOVE`, `SHRINK SPACE`, export/import, or an update that moves a row between partitions. So never store ROWIDs long term.

```sql
-- Delete duplicate emails, keeping one row each (the lowest ROWID, which is not necessarily the oldest)
DELETE FROM customers
WHERE  ROWID NOT IN (SELECT MIN(ROWID)
                     FROM   customers
                     GROUP  BY email);

-- Same thing with a correlated subquery
DELETE FROM customers c
WHERE  ROWID > (SELECT MIN(ROWID) FROM customers c2 WHERE c2.email = c.email);
```

**ROWNUM in detail**

Oracle gives each row that passes the WHERE clause the next ROWNUM, starting at 1. A row only "keeps" its number if it passes every condition. That explains the famous behaviour:

```sql
SELECT * FROM employees WHERE ROWNUM = 1;   -- 1 row
SELECT * FROM employees WHERE ROWNUM <= 5;  -- 5 rows
SELECT * FROM employees WHERE ROWNUM = 2;   -- 0 rows!
SELECT * FROM employees WHERE ROWNUM > 1;   -- 0 rows!
```

Why `ROWNUM = 2` returns nothing: the first row gets ROWNUM 1 and fails the test. The next row is then also numbered 1, fails again, and so on. No row ever reaches 2.

**The ORDER BY trap**

```sql
-- WRONG: takes any 5 rows, THEN sorts those 5
SELECT last_name, salary FROM employees
WHERE  ROWNUM <= 5
ORDER  BY salary DESC;

-- RIGHT (classic): sort in an inline view first
SELECT * FROM (SELECT last_name, salary FROM employees ORDER BY salary DESC)
WHERE  ROWNUM <= 5;

-- RIGHT (12c+): row-limiting clause
SELECT last_name, salary FROM employees
ORDER  BY salary DESC
FETCH FIRST 5 ROWS ONLY;
```

**Pagination: rows 11 to 20**

```sql
-- Classic three-level ROWNUM pattern
SELECT * FROM (
    SELECT a.*, ROWNUM rn FROM (
        SELECT * FROM employees ORDER BY salary DESC
    ) a WHERE ROWNUM <= 20
) WHERE rn > 10;

-- 12c+
SELECT * FROM employees
ORDER  BY salary DESC
OFFSET 10 ROWS FETCH NEXT 10 ROWS ONLY;
```

Other FETCH options: `FETCH FIRST 3 ROWS WITH TIES` (includes rows tied with the last one) and `FETCH FIRST 10 PERCENT ROWS ONLY`.

**ROW\_NUMBER vs RANK vs DENSE\_RANK**

For salaries 9000, 8000, 8000, 7000 ordered high to low:

| Salary | ROW\_NUMBER() | RANK() | DENSE\_RANK() |
| --- | --- | --- | --- |
| 9000 | 1 | 1 | 1 |
| 8000 | 2 | 2 | 2 |
| 8000 | 3 | 2 | 2 |
| 7000 | 4 | 4 (skips 3) | 3 (no gap) |

```sql
-- Nth highest salary (here N = 3): use DENSE_RANK so ties don't skip numbers
SELECT DISTINCT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS dr
    FROM   employees
) WHERE dr = 3;

-- Highest-paid employee in EACH department
SELECT * FROM (
    SELECT e.*, ROW_NUMBER() OVER (PARTITION BY department_id
                                   ORDER BY salary DESC) AS rn
    FROM   employees e
) WHERE rn = 1;
```

**Traps**

- `ROWNUM = n` (n > 1) and `ROWNUM > n` always return zero rows on their own. Alias ROWNUM in an inner query, then filter the alias outside.
- ROWNUM is assigned before ORDER BY in the same query block. Always sort in an inline view first.
- You cannot filter on an analytic function in the same query's WHERE (`WHERE ROW_NUMBER() OVER(...) = 1` gives ORA-30483). Wrap it in a subquery.
- ROWID is unique within a table, but don't treat it as a primary key: it can change.

## 5. NULL handling

NULL means "unknown", so any comparison with NULL using `=`, `<>`, `<` and so on gives UNKNOWN, which a WHERE clause treats as false. Always test with `IS NULL` / `IS NOT NULL`.

**The NULL functions**

| Function | Returns | Example | Result |
| --- | --- | --- | --- |
| `NVL(a, b)` | `b` if `a` is NULL, else `a` | `NVL(commission_pct, 0)` | 0 for NULL commissions |
| `NVL2(a, b, c)` | `b` if `a` is NOT NULL, else `c` | `NVL2(commission_pct, 'Yes', 'No')` | 'Yes' / 'No' |
| `NULLIF(a, b)` | NULL if `a = b`, else `a` | `NULLIF(10, 10)` | NULL |
| `COALESCE(a, b, c, ...)` | First non-NULL argument | `COALESCE(mobile, office_ph, 'none')` | first available phone |
| `LNNVL(condition)` | TRUE if the condition is FALSE or UNKNOWN | `WHERE LNNVL(commission_pct > 0.2)` | includes NULL rows |

NVL vs COALESCE: NVL takes exactly 2 arguments and always evaluates both. COALESCE takes any number, stops at the first non-NULL, and is ANSI standard. NVL converts `b` to the datatype of `a`, while COALESCE needs all arguments to be of compatible types.

**Divide-by-zero guard**

```sql
SELECT revenue / NULLIF(units, 0) AS price_per_unit FROM sales;  -- NULL instead of ORA-01476
```

**NULL in arithmetic, strings and aggregates**

```sql
SELECT 100 + NULL           FROM dual;  -- NULL
SELECT 'Aesh' || NULL       FROM dual;  -- 'Aesh' (Oracle ignores NULL in ||)
SELECT LENGTH('')           FROM dual;  -- NULL, because '' IS NULL in Oracle

-- Aggregates skip NULLs
SELECT AVG(commission_pct)          AS avg_of_earners,   -- average over non-NULL rows only
       AVG(NVL(commission_pct, 0))  AS avg_of_everyone   -- NULL counted as 0
FROM   employees;
```

**The NOT IN trap (asked constantly)**

```sql
-- If the subquery returns even ONE NULL, this returns ZERO rows
SELECT last_name FROM employees
WHERE  employee_id NOT IN (SELECT manager_id FROM employees);
```

`x NOT IN (1, 2, NULL)` expands to `x <> 1 AND x <> 2 AND x <> NULL`. The last part is UNKNOWN, so the whole condition is never TRUE. Two fixes:

```sql
-- Fix 1: filter NULLs out
WHERE employee_id NOT IN (SELECT manager_id FROM employees WHERE manager_id IS NOT NULL)

-- Fix 2: NOT EXISTS is NULL-safe (outer query written as FROM employees e)
WHERE NOT EXISTS (SELECT 1 FROM employees m WHERE m.manager_id = e.employee_id)
```

`IN` with a NULL in the list is fine: `x IN (1, NULL)` is just `x = 1 OR x = NULL`, so matching rows still come back.

**Sorting NULLs**

NULLs sort as if they were the largest value: last in `ASC`, first in `DESC`. Override with `ORDER BY commission_pct DESC NULLS LAST`.

**Traps**

- `WHERE col = NULL` returns no rows and raises no error. It must be `IS NULL`.
- `NULLIF(NULL, x)` is not allowed: the first argument cannot be the literal NULL.
- An empty string `''` is NULL in Oracle, so `WHERE name = ''` never matches anything.
- `COUNT(col)` skips NULLs; `COUNT(*)` does not (see section 8).
- In GROUP BY, DISTINCT and set operators, all NULLs are treated as one group.

## 6. Strings: datatypes, quoting and functions

The string questions that trip people up are about padding, quotes, and functions that look alike but behave differently.

**CHAR vs VARCHAR2 vs VARCHAR vs NCHAR**

| Type | Storage | Key fact |
| --- | --- | --- |
| `CHAR(n)` | Fixed length, padded with spaces to n | `CHAR(5)` stores `'ab'` as `'ab   '` |
| `VARCHAR2(n)` | Variable length, no padding | Max 4000 bytes (32767 with `MAX_STRING_SIZE = EXTENDED`) |
| `VARCHAR` | Currently the same as VARCHAR2 | Reserved by Oracle for future change, so always use VARCHAR2 |
| `NCHAR` / `NVARCHAR2` | Unicode national character set | For multilingual data |

`VARCHAR2(10 BYTE)` vs `VARCHAR2(10 CHAR)`: with multi-byte characters (e.g. Hindi or emoji in AL32UTF8), 10 BYTE may hold fewer than 10 characters.

Comparison trap: when both sides are CHAR or literals, Oracle pads the shorter one with spaces before comparing, so `'ab' = 'ab   '` is TRUE. If either side is VARCHAR2, there is no padding, and a CHAR column compared with a VARCHAR2 variable holding `'ab'` does not match.

**Quotes inside strings**

```sql
SELECT 'It''s Aesh''s query' FROM dual;     -- double the single quote
SELECT q'[It's Aesh's query]' FROM dual;    -- q-quote: no doubling needed
-- Other q-quote delimiters: q'{...}'  q'<...>'  q'(...)'  q'!...!'
```

In SQL\*Plus and SQL Developer, `&` starts a substitution variable, so `'R&D'` prompts for input. Run `SET DEFINE OFF` first.

**Look-alike functions**

| Pair | Difference | Example |
| --- | --- | --- |
| `CONCAT` vs `\|\|` | CONCAT takes exactly 2 arguments; `\|\|` chains any number | `CONCAT(CONCAT(a, ' '), b)` = `a \|\| ' ' \|\| b` |
| `REPLACE` vs `TRANSLATE` | REPLACE swaps whole substrings; TRANSLATE maps character by character | `REPLACE('abcabc','ab','X')` = `'XcXc'`; `TRANSLATE('abc','ab','XY')` = `'XYc'` |
| `TRIM` vs `LTRIM`/`RTRIM` | TRIM removes one character; LTRIM/RTRIM remove any from a set | `TRIM(LEADING '0' FROM '00120')` = `'120'`; `LTRIM('xxyabc','xy')` = `'abc'` |
| `SUBSTR` vs `INSTR` | SUBSTR extracts; INSTR returns a position (0 if not found) | `SUBSTR('ORACLE', 2, 3)` = `'RAC'`; `INSTR('ORACLE','A')` = 3 |
| `LENGTH` vs `LENGTHB` | Characters vs bytes | differ for multi-byte text |

**Handy behaviours to memorise**

```sql
SELECT SUBSTR('ORACLE', -3)              FROM dual;  -- 'CLE'  (negative = count from the end)
SELECT SUBSTR('ORACLE', 0, 2)            FROM dual;  -- 'OR'   (position 0 is treated as 1)
SELECT INSTR('a-b-c-d', '-', 1, 2)       FROM dual;  -- 4      (2nd occurrence)
SELECT INSTR('a-b-c-d', '-', -1)         FROM dual;  -- 6      (search backwards from the end)
SELECT LPAD('Oracle', 3)                 FROM dual;  -- 'Ora'  (LPAD/RPAD also TRUNCATE)
SELECT LPAD('7', 3, '0')                 FROM dual;  -- '007'
SELECT INITCAP('aDITYA kUMAR')           FROM dual;  -- 'Aditya Kumar'
SELECT TRANSLATE('abc', 'ab', 'X')       FROM dual;  -- 'Xc'   (b has no partner, so it is removed)
```

**Traps**

- `TRANSLATE(str, '0123456789', '')` returns NULL for every row, because `''` is NULL. To strip digits, write `TRANSLATE(str, 'x0123456789', 'x')` or use `REGEXP_REPLACE(str, '[0-9]')`.
- `LENGTH('')` is NULL, not 0.
- `LPAD`/`RPAD` cut the string if the target length is shorter than the input.
- `INSTR` returns 0 when not found, not NULL, so test `INSTR(...) > 0`.

## 7. Dates and timestamps

An Oracle DATE always stores a time down to the second, even if you never see it. Most date bugs come from that hidden time and from implicit string-to-date conversion.

**Date types and "now" functions**

| Item | What it gives |
| --- | --- |
| `DATE` | Date + time to the second, no time zone |
| `TIMESTAMP` | Adds fractional seconds |
| `TIMESTAMP WITH TIME ZONE` | Adds a stored time zone |
| `TIMESTAMP WITH LOCAL TIME ZONE` | Stored normalised, shown in the session's time zone |
| `SYSDATE` / `SYSTIMESTAMP` | Database server's OS clock |
| `CURRENT_DATE` / `CURRENT_TIMESTAMP` | Session's time zone (e.g. your IST client vs a UTC server) |
| `LOCALTIMESTAMP` | Session time zone, TIMESTAMP without zone info |

**Date arithmetic**

```sql
SELECT SYSDATE + 1                          FROM dual;  -- tomorrow, same time
SELECT SYSDATE + 1/24                       FROM dual;  -- one hour later
SELECT SYSDATE + 30/(24*60)                 FROM dual;  -- 30 minutes later
SELECT DATE '2026-12-31' - DATE '2026-12-02' FROM dual; -- 29 (a NUMBER of days)
SELECT SYSDATE + INTERVAL '2' HOUR          FROM dual;  -- interval literal
-- DATE + DATE is an error (ORA-00975). TIMESTAMP - TIMESTAMP gives an INTERVAL.
```

**Key date functions**

| Function | Example | Result |
| --- | --- | --- |
| `ADD_MONTHS` | `ADD_MONTHS(DATE '2026-01-31', 1)` | 28-FEB-2026 (clamps to month end) |
| `ADD_MONTHS` | `ADD_MONTHS(DATE '2026-02-28', 1)` | 31-MAR-2026 (last day stays last day) |
| `MONTHS_BETWEEN` | `MONTHS_BETWEEN(DATE '2026-12-01', DATE '2026-06-01')` | 6 (later date first, else negative) |
| `LAST_DAY` | `LAST_DAY(DATE '2028-02-10')` | 29-FEB-2028 |
| `NEXT_DAY` | `NEXT_DAY(DATE '2026-12-02', 'FRIDAY')` | 04-DEC-2026 (day name depends on NLS language) |
| `TRUNC` | `TRUNC(SYSDATE)` | today at 00:00:00 |
| `TRUNC` | `TRUNC(DATE '2026-12-02', 'MM')` / `'YYYY'` | 01-DEC-2026 / 01-JAN-2026 |
| `ROUND` | `ROUND(DATE '2026-12-16', 'MM')` | 01-JAN-2027 (rounds up from the 16th) |
| `EXTRACT` | `EXTRACT(YEAR FROM hire_date)` | 2026 |

**TO\_CHAR / TO\_DATE format traps**

| Format | Meaning | Watch out |
| --- | --- | --- |
| `MM` vs `MI` | Month vs minutes | `'HH24:MM'` silently shows the month as minutes |
| `HH` vs `HH24` | 12-hour vs 24-hour | `HH` without `AM`/`PM` is ambiguous |
| `Month` / `Day` | Full name, padded with spaces to the longest name | `TO_CHAR(d, 'Month')` gives `'May      '` |
| `fm` | Fill mode: removes padding and leading zeros | `TO_CHAR(DATE '2026-05-07', 'fmDD Month YYYY')` = `'7 May 2026'` |
| `YY` vs `RR` | Two-digit year rules | In 2026, `TO_DATE('95','YY')` = 2095, `TO_DATE('95','RR')` = 1995 |
| `D` / `DAY` / `IW` | Day of week / ISO week | `D` numbering depends on `NLS_TERRITORY` |

**Querying a single day correctly**

```sql
-- WRONG: misses every row whose time is not exactly 00:00:00
WHERE hire_date = DATE '2026-03-01'

-- OK but disables a normal index on hire_date
WHERE TRUNC(hire_date) = DATE '2026-03-01'

-- BEST: half-open range, index-friendly
WHERE hire_date >= DATE '2026-03-01'
AND   hire_date <  DATE '2026-03-02'
```

**Traps**

- `WHERE hire_date = '01-MAR-26'` relies on the session's `NLS_DATE_FORMAT` and breaks on other clients. Use `DATE 'YYYY-MM-DD'` literals or `TO_DATE('01-03-2026', 'DD-MM-YYYY')`.
- `BETWEEN DATE '2026-03-01' AND DATE '2026-03-31'` excludes 31 March after midnight.
- `EXTRACT(HOUR FROM SYSDATE)` raises ORA-30076. For a DATE, use `TO_CHAR(SYSDATE, 'HH24')` or `EXTRACT(HOUR FROM CAST(SYSDATE AS TIMESTAMP))`.
- `MONTHS_BETWEEN` returns a fraction for most date pairs. Wrap it in `TRUNC` or `FLOOR` to get whole months, e.g. for experience in years: `TRUNC(MONTHS_BETWEEN(SYSDATE, hire_date) / 12)`.

## 8. Classic "X vs Y" pairs

These pairs are interview favourites because each looks interchangeable until you hit the one difference that matters.

### Set operators: UNION vs UNION ALL vs INTERSECT vs MINUS

| Operator | Returns | Duplicates | Speed |
| --- | --- | --- | --- |
| `UNION` | Rows from either query | Removed | Slower (needs a sort or hash) |
| `UNION ALL` | Rows from either query | Kept | Fastest |
| `INTERSECT` | Rows in both queries | Removed | Needs a sort or hash |
| `MINUS` (also `EXCEPT` from 21c) | Rows in the first query but not the second | Removed | Needs a sort or hash |

Rules: both queries need the same number of columns with compatible types. Result column names come from the first query. Only one `ORDER BY` is allowed, at the very end, using a position or a first-query name. Set operators treat NULLs as equal to each other.

### DELETE vs TRUNCATE vs DROP

| Point | DELETE | TRUNCATE | DROP |
| --- | --- | --- | --- |
| Type | DML | DDL | DDL |
| WHERE clause | Yes | No, removes all rows | No, removes the table |
| Rollback | Yes, until COMMIT | No (auto-commits) | No, but `FLASHBACK TABLE ... TO BEFORE DROP` recovers it from the recycle bin |
| Fires DML triggers | Yes | No | No |
| Frees space / resets high-water mark | No | Yes | Yes |
| Table structure, indexes, grants | Kept | Kept | Removed (with `PURGE`, gone for good) |
| Speed on big tables | Slow (generates undo per row) | Very fast | Very fast |

TRUNCATE fails with ORA-02266 if an enabled foreign key from another table references it. From 12c, `TRUNCATE TABLE ... CASCADE` works when that foreign key is `ON DELETE CASCADE`.

### WHERE vs HAVING, and the order a query runs in

WHERE filters rows before grouping and cannot use aggregates. HAVING filters groups after aggregation.

Logical execution order:

1. `FROM` / `JOIN`
2. `WHERE`
3. `GROUP BY`
4. `HAVING`
5. `SELECT` (column aliases are created here)
6. `DISTINCT`
7. `ORDER BY`

This order explains several rules. A column alias cannot be used in WHERE, GROUP BY or HAVING, but it can be used in ORDER BY. An aggregate cannot be used in WHERE (ORA-00934).

```sql
SELECT department_id, AVG(salary) AS avg_sal
FROM   employees
WHERE  hire_date >= DATE '2020-01-01'     -- row filter
GROUP  BY department_id
HAVING AVG(salary) > 8000                  -- group filter (not avg_sal)
ORDER  BY avg_sal DESC;                    -- alias OK here
```

### COUNT(\*) vs COUNT(1) vs COUNT(col) vs COUNT(DISTINCT col)

| Form | Counts |
| --- | --- |
| `COUNT(*)` | All rows, including all-NULL rows |
| `COUNT(1)` | Same as `COUNT(*)`, with identical performance in Oracle |
| `COUNT(commission_pct)` | Rows where that column is NOT NULL |
| `COUNT(DISTINCT department_id)` | Distinct non-NULL values |

COUNT never returns NULL; it returns 0 when nothing matches. `SUM`, `AVG`, `MAX` and `MIN` return NULL on an empty set.

### IN vs EXISTS (and their NOT forms)

| Point | IN / NOT IN | EXISTS / NOT EXISTS |
| --- | --- | --- |
| Checks | Value is in a list or subquery result | Subquery returns at least one row |
| NULL in the subquery | NOT IN returns no rows | NOT EXISTS is unaffected |
| Typical use | Small, fixed lists: `IN ('IT', 'HR')` | Correlated checks against another table |

The optimizer often rewrites both into the same join, so pick the NULL-safe form (`NOT EXISTS`) for negative checks.

### ANY / SOME vs ALL

| Expression | Means |
| --- | --- |
| `salary > ANY (subquery)` | Greater than the smallest value |
| `salary > ALL (subquery)` | Greater than the largest value |
| `salary < ANY (subquery)` | Less than the largest value |
| `salary < ALL (subquery)` | Less than the smallest value |
| `= ANY` | Same as `IN` |
| `<> ALL` | Same as `NOT IN` (with the same NULL trap) |

### ROUND vs TRUNC on numbers

```sql
SELECT ROUND(15.75, 1), TRUNC(15.75, 1) FROM dual;  -- 15.8, 15.7
SELECT ROUND(15.5),     TRUNC(15.5)     FROM dual;  -- 16,   15
SELECT ROUND(1250, -2), TRUNC(1299, -2) FROM dual;  -- 1300, 1200  (negative = left of the decimal point)
SELECT ROUND(-2.5)                       FROM dual;  -- -3  (rounds half away from zero)
```

## 9. Pseudocolumns, DUAL, hierarchies and sequences

Pseudocolumns look like columns but are not stored in the table. ROWID and ROWNUM are two; LEVEL, NEXTVAL and CURRVAL are the others you will meet most.

**DUAL**

DUAL is a one-row, one-column table (column `DUMMY`, value `'X'`) owned by SYS. Use it to evaluate an expression once: `SELECT SYSDATE FROM dual;`. From 23ai, `FROM dual` is optional, so `SELECT SYSDATE;` also works.

**Hierarchical queries: CONNECT BY and LEVEL**

```sql
-- Org chart from the top down
SELECT LEVEL,
       LPAD(' ', (LEVEL - 1) * 2) || last_name  AS org_chart,
       SYS_CONNECT_BY_PATH(last_name, '/')       AS path,
       CONNECT_BY_ROOT last_name                 AS top_boss,
       CONNECT_BY_ISLEAF                         AS is_leaf     -- 1 = no reports
FROM   employees
START  WITH manager_id IS NULL
CONNECT BY PRIOR employee_id = manager_id
ORDER  SIBLINGS BY last_name;
```

- `START WITH` picks the root rows.
- `CONNECT BY PRIOR employee_id = manager_id` walks downward: the parent's employee\_id equals the child's manager\_id. Swap the sides to walk upward.
- `LEVEL` is 1 for the root, 2 for its children, and so on.
- `ORDER SIBLINGS BY` sorts within each level without breaking the tree. A plain ORDER BY would scramble it.
- A loop in the data raises ORA-01436. `CONNECT BY NOCYCLE` plus `CONNECT_BY_ISCYCLE` finds it.

**Number and date generators**

```sql
SELECT LEVEL AS n FROM dual CONNECT BY LEVEL <= 10;                     -- 1 to 10
SELECT DATE '2026-12-01' + LEVEL - 1 AS d FROM dual CONNECT BY LEVEL <= 31;  -- every day in Dec 2026
```

**Sequences: NEXTVAL and CURRVAL**

```sql
CREATE SEQUENCE emp_seq START WITH 1000 INCREMENT BY 1 CACHE 20;

INSERT INTO emp (emp_id, name) VALUES (emp_seq.NEXTVAL, 'Aesh');
SELECT emp_seq.CURRVAL FROM dual;   -- 1000, the last value THIS session got

-- 12c+ alternatives
CREATE TABLE emp2 (emp_id NUMBER GENERATED ALWAYS AS IDENTITY, name VARCHAR2(50));
CREATE TABLE emp3 (emp_id NUMBER DEFAULT emp_seq.NEXTVAL,    name VARCHAR2(50));
```

**Traps**

- `CURRVAL` before any `NEXTVAL` in your session raises ORA-08002. CURRVAL is per session, so it never shows another user's value.
- Sequences have gaps. A rolled-back transaction does not return its number, and cached values are lost on a restart. Never rely on sequences for gap-free invoice numbers.
- `NEXTVAL` is not allowed in a subquery, a view's query, or a SELECT with `DISTINCT`, `GROUP BY`, `ORDER BY` or a set operator.
- Using `NEXTVAL` twice in one row (`SELECT s.NEXTVAL, s.NEXTVAL FROM dual`) gives the same value both times.
- `GENERATED ALWAYS AS IDENTITY` rejects any explicit value you insert. Use `GENERATED BY DEFAULT` if you need to supply values sometimes.

## 10. One-page cheat sheet

Revise this table the night before an exam.

| Topic | Remember this |
| --- | --- |
| LIKE wildcards | `%` = any run of characters, `_` = exactly one |
| ESCAPE | `LIKE 'SA\_%' ESCAPE '\'`; escape char is 1 character and must precede `%`, `_` or itself |
| DECODE vs CASE | DECODE: Oracle-only, equality only, NULL matches NULL. CASE: ANSI, ranges, works in PL/SQL, simple CASE never matches NULL |
| DECODE return type | Type of the first result; NULL or CHAR first result gives VARCHAR2 |
| REGEXP\_LIKE | A condition; unanchored patterns match anywhere, so use `^...$` |
| REGEXP\_REPLACE | Occurrence 0 (default) = replace all; `\1`...`\9` back-references |
| REGEXP\_SUBSTR subexpr | 6th argument pulls out one bracketed group |
| POSIX classes | Always inside double brackets: `[[:digit:]]` |
| ROWID | 18-char physical address; fastest access; changes if the row moves; dedup with `MIN(ROWID)` |
| ROWNUM | Assigned after WHERE, before ORDER BY; `= 1` and `<= n` work, `= 2` and `> 1` return nothing |
| Top-N | Sort in an inline view, then ROWNUM; or `FETCH FIRST n ROWS ONLY` (12c+) |
| Ranking | 9000, 8000, 8000, 7000 → ROW\_NUMBER 1-2-3-4, RANK 1-2-2-4, DENSE\_RANK 1-2-2-3 |
| NULL compare | Only `IS NULL` / `IS NOT NULL`; `= NULL` is never true |
| NOT IN | One NULL in the subquery → zero rows; use NOT EXISTS |
| Empty string | `''` IS NULL in Oracle; `LENGTH('')` is NULL |
| NVL / NVL2 / NULLIF / COALESCE | if-null / if-not-null-else / null-if-equal / first non-null |
| `\|\|` with NULL | `'A' \|\| NULL` = `'A'` |
| CHAR | Blank-padded; padded comparison only when both sides are CHAR or literals |
| q-quote | `q'[It's]'` avoids doubling quotes |
| TRANSLATE | Char-by-char; a `''` target makes the whole result NULL |
| DATE | Always has a time; use `>= day AND < day + 1` |
| Date maths | `+1` = 1 day, `+1/24` = 1 hour; date − date = days; date + date = error |
| ADD\_MONTHS | Clamps to month end; last day stays last day |
| Formats | `MM` month vs `MI` minute; `fm` removes padding; `RR` vs `YY` century rule |
| EXTRACT | Only YEAR/MONTH/DAY from a DATE; HOUR needs a TIMESTAMP |
| UNION vs UNION ALL | UNION removes duplicates (slower); UNION ALL keeps all |
| DELETE / TRUNCATE / DROP | DML + rollback + WHERE / DDL, all rows, no rollback / DDL, table gone (recycle bin) |
| WHERE vs HAVING | Rows before grouping vs groups after; no aggregates in WHERE; aliases only in ORDER BY |
| COUNT | `COUNT(*)` = `COUNT(1)` counts all rows; `COUNT(col)` skips NULLs; COUNT never returns NULL |
| ANY / ALL | `> ANY` = above the min; `> ALL` = above the max |
| Sequences | NEXTVAL before CURRVAL; CURRVAL is per session; gaps are normal |

## 11. Practice questions

Try all 20 before scrolling to the answers. Most are "predict the output" questions, which is how these topics usually appear in assessments.

### Questions

1. How many rows does `SELECT * FROM employees WHERE ROWNUM = 2;` return?
2. Write a WHERE clause that finds last names containing an underscore.
3. What do these return? (a) `DECODE(NULL, NULL, 'Match', 'No match')` (b) `CASE NULL WHEN NULL THEN 'Match' ELSE 'No match' END`
4. What does `SELECT 'X' FROM dual WHERE 5 NOT IN (1, 2, NULL);` return?
5. What does `SELECT LENGTH('') FROM dual;` return?
6. What is `ADD_MONTHS(DATE '2026-01-31', 1)`?
7. What is `REGEXP_COUNT('banana', 'an')`?
8. What does `TRANSLATE('a1b2c3', '0123456789', '')` return, and how do you fix it?
9. Write a query for the 3rd highest distinct salary.
10. For salaries 100, 90, 90, 80 (descending), what RANK and DENSE\_RANK does 80 get?
11. Delete duplicate rows from `customers` (same email), keeping one per email.
12. Why might `WHERE hire_date = DATE '2026-03-01'` miss rows hired that day? Give the fix.
13. What does `SELECT 'A' || NULL || 'B' FROM dual;` return?
14. What does `SELECT NVL2(NULL, 'X', 'Y') FROM dual;` return?
15. Can you use a SELECT-list alias in WHERE? In ORDER BY?
16. What happens with `SELECT EXTRACT(HOUR FROM SYSDATE) FROM dual;`?
17. What does `REGEXP_SUBSTR('aesh@cognizant.com', '[^@]+', 1, 2)` return?
18. Can a TRUNCATE be rolled back? Does it fire DELETE triggers?
19. What does `WHERE salary > ALL (SELECT salary FROM employees WHERE department_id = 60)` mean?
20. Why is `SELECT * FROM employees WHERE ROWNUM <= 3 ORDER BY salary DESC;` not the top 3 earners? Rewrite it.

### Answers

1. **0 rows.** The first row gets ROWNUM 1 and fails `= 2`; the next row is numbered 1 again, so no row ever reaches 2.
2. `WHERE last_name LIKE '%\_%' ESCAPE '\'`
3. (a) `'Match'`: DECODE treats NULL as equal to NULL. (b) `'No match'`: simple CASE uses `=`, and `NULL = NULL` is UNKNOWN.
4. **No rows.** `5 <> NULL` is UNKNOWN, so the whole NOT IN is never TRUE.
5. **NULL.** `''` is NULL in Oracle.
6. **28-FEB-2026.** ADD\_MONTHS clamps to the last day of the target month.
7. **2.** "b-an-an-a" has two non-overlapping `an` matches.
8. **NULL**, because the `''` argument is NULL. Fix: `TRANSLATE('a1b2c3', 'x0123456789', 'x')` = `'abc'`, or `REGEXP_REPLACE('a1b2c3', '[0-9]')`.
9. `SELECT DISTINCT salary FROM (SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) dr FROM employees) WHERE dr = 3;` (or `ORDER BY salary DESC OFFSET 2 ROWS FETCH NEXT 1 ROW ONLY` on `SELECT DISTINCT salary`).
10. **RANK = 4, DENSE\_RANK = 3.**
11. `DELETE FROM customers WHERE ROWID NOT IN (SELECT MIN(ROWID) FROM customers GROUP BY email);`
12. DATE values carry a time, so only rows at exactly 00:00:00 match. Fix: `WHERE hire_date >= DATE '2026-03-01' AND hire_date < DATE '2026-03-02'`.
13. **'AB'.** Oracle's `||` ignores NULL.
14. **'Y'.** The first argument is NULL, so the third argument is returned.
15. **WHERE: no** (ORA-00904), because WHERE runs before SELECT. **ORDER BY: yes**, because it runs last.
16. **ORA-30076** (invalid extract field). Use `TO_CHAR(SYSDATE, 'HH24')` or cast to TIMESTAMP first.
17. **'cognizant.com'**, the second run of non-`@` characters.
18. **No and no.** TRUNCATE is DDL with an implicit commit, and it does not fire DML triggers.
19. Salary greater than the **highest** salary in department 60. (If that subquery returned no rows, the condition would be TRUE for every row.)
20. ROWNUM is assigned before ORDER BY, so it takes any 3 rows and then sorts them. Rewrite: `SELECT * FROM (SELECT * FROM employees ORDER BY salary DESC) WHERE ROWNUM <= 3;` or `... ORDER BY salary DESC FETCH FIRST 3 ROWS ONLY;`



https://fa-esdu-dev9-saasfademo1.ds-fa.oraclepdemos.com/hcmRestApi/resources/11.13.18.05/workers?q=PersonNumber='10' and DateOfBirth is null&limit=5&fields=PersonNumber,DisplayName;names:FirstName,LastName;emails:EmailType,EmailAddress,PrimaryFlag;phones:PhoneType,CountryCodeNumber,AreaCode,PhoneNumber;workRelationships:LegalEmployerName,StartDate,TerminationDate,PrimaryFlag;workRelationships.assignments:AssignmentNumber,DepartmentName,LocationCode,PrimaryFlag&onlyData=true&expand=workRelationships.assignments.gradeSteps&expand=all&expand=emails&orderBy=PersonNumber:asc&offset=10&q=PersonNumber='10' and emails.EmailAddress like '%cognizant%