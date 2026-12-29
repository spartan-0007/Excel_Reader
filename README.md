# Excel_Reader

A Java command-line utility that reads a bank escalation matrix from an Excel (`.xlsx`) file and inserts each row into a MySQL database. For every row it looks up the bank, chooses the contact email and feature (RTGS / NEFT), and maps the escalation level (L1, L2, L3) to a number.

## Contents

- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Database setup](#database-setup)
- [Excel file format](#excel-file-format)
- [Configuration](#configuration)
- [Running the import](#running-the-import)
- [Transformation rules](#transformation-rules)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)

## How it works

```mermaid
flowchart TD
    A[Open .xlsx file and MySQL connection] --> B[Read next row from first sheet]
    B --> C[Take first 4 characters of column A]
    C --> D[Look up bank in i_banks]
    D --> E[Choose email and feature]
    E --> F[Map FLAG to level_id]
    F --> G[Insert into i_escalation_contacts]
    G --> B
```

The first row is treated as a header and skipped. Only the first sheet is read.

## Tech stack

- Java
- Apache POI 5.2.3 (Excel parsing)
- MySQL with MySQL Connector/J 8.0.33
- Log4j 2.20.0
- Gradle (Kotlin DSL)

## Project structure

```
Excel_Reader/
├── README.md
└── ExcelReader/
    ├── build.gradle.kts
    ├── settings.gradle.kts
    └── src/main/java/org/example/
        └── ExcelToDatabase.java    # All application logic
```

## Prerequisites

- JDK 17 or later
- Gradle installed (the repository has no Gradle wrapper)
- A running MySQL server

## Database setup

The program connects to `sfms_intranet_db` and expects two tables, `i_banks` and `i_escalation_contacts`.

The repository does not include a schema. The script below is a **minimal example inferred from the queries in the code**, for local testing. If you have an existing database, use its schema instead.

```sql
CREATE DATABASE IF NOT EXISTS sfms_intranet_db;
USE sfms_intranet_db;

CREATE TABLE i_banks (
    id              INT AUTO_INCREMENT PRIMARY KEY,
    bank_short_name VARCHAR(4) NOT NULL UNIQUE
);

CREATE TABLE i_escalation_contacts (
    id             BIGINT AUTO_INCREMENT PRIMARY KEY,
    bank_id        INT NULL,
    contact_email  VARCHAR(255),
    contact_name   VARCHAR(255),
    contact_number VARCHAR(100),
    feature        VARCHAR(20),
    level_id       BIGINT,
    designation    VARCHAR(255),
    FOREIGN KEY (bank_id) REFERENCES i_banks(id)
);

INSERT INTO i_banks (bank_short_name) VALUES ('ABCD');
```

## Excel file format

Columns are read by position, so their order matters. Header names do not.

| Column | Index | Content | Stored as |
|---|---|---|---|
| A | 0 | Bank ID (first 4 characters identify the bank) | `bank_id`, after lookup |
| B | 1 | Applicant name | `contact_name` |
| C | 2 | RTGS group email | `contact_email` (first choice) |
| D | 3 | NEFT group email | `contact_email` (fallback) |
| E | 4 | Other email | Not stored |
| F | 5 | Contact number | `contact_number` |
| G | 6 | Phone number | Not stored |
| H | 7 | Designation | `designation` |
| I | 8 | FLAG (`L1`, `L2`, `L3`) | `level_id` |

**Format every cell as Text**, including phone numbers. A numeric cell stops the import with an error. Columns E and G are not stored but are still read, so the same rule applies to them.

Example row (made-up data):

| A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|
| ABCD0001234 | Asha Rao | rtgs@example.com | neft@example.com | other@example.com | 9000000000 | 0400000000 | Manager | L1 |

## Configuration

All settings are hardcoded in `ExcelToDatabase.java`. Edit them before running.

| Setting | Default |
|---|---|
| `DB_URL` | `jdbc:mysql://localhost:3306/sfms_intranet_db` |
| `USER` | `root` |
| `PASSWORD` | `root` |
| `excelFilePath` | `D:\FiletoRead\ESCALATION_MATRIX_03042025.xlsx` |

In Java strings, write Windows backslashes twice (`D:\\folder\\file.xlsx`) or use forward slashes.

## Running the import

The build file has no run task. Add the `application` plugin to `ExcelReader/build.gradle.kts` by changing the `plugins` block and adding the `application` block:

```kotlin
plugins {
    id("java")
    application
}

application {
    mainClass.set("ExcelToDatabase")
}
```

The source file has no `package` declaration, so the class name has no `org.example` prefix.

Then run:

```bash
cd ExcelReader
gradle run
```

Alternatively, open the `ExcelReader` folder in IntelliJ IDEA and run `ExcelToDatabase.main()`.

A successful run prints:

```
Data inserted successfully!
```

Check the result:

```sql
SELECT * FROM i_escalation_contacts ORDER BY id DESC LIMIT 10;
```

## Transformation rules

**Bank lookup.** The first 4 characters of column A are matched against `i_banks.bank_short_name`. If there is no match, or the value is shorter than 4 characters, `bank_id` is `NULL`.

**Email and feature.**

| Condition | `contact_email` | `feature` |
|---|---|---|
| RTGS email present | RTGS email | `RTGS & NEFT` |
| Otherwise, NEFT email present | NEFT email | `NEFT` |
| Neither present | empty | empty |

If both emails are present, the NEFT email is not stored.

**Level.** `L1`, `L2` and `L3` map to `1`, `2` and `3`, ignoring case. Any other value, including one with extra spaces, maps to `0`.

## Troubleshooting

| Error | Cause and fix |
|---|---|
| `FileNotFoundException` | Check `excelFilePath`. |
| `Access denied for user` | Check `USER` and `PASSWORD`. |
| `Communications link failure` | Check that MySQL is running and `DB_URL` is correct. |
| `IllegalStateException: Cannot get a STRING value from a NUMERIC cell` | Convert the cell to Text. |
| `NullPointerException` at `getStringCellValue` | A cell in the row does not exist. Make sure the row has all nine columns. |
| `Table ... doesn't exist` | Create the tables or point `DB_URL` to the right database. |

**Before rerunning a failed import**, remove the rows it already inserted. Each insert is committed immediately, so a failure partway leaves partial data.

## Known limitations

- No transaction or rollback.
- Running the same file twice creates duplicate rows.
- No validation of emails, phone numbers or FLAG values.
- File path and credentials are hardcoded.
- One database round trip for each lookup and insert, with no batching.
- No automated tests.

## Possible improvements

- Pass the file path as an argument and read credentials from environment variables.
- Use `DataFormatter` to read numeric cells safely, and handle missing cells.
- Wrap the import in a transaction and use batch inserts.
- Report skipped or unmatched rows.
- Add a `.gitignore` for `build/` and a Gradle wrapper.

## Security note

Do not commit real escalation spreadsheets or production database credentials to the repository.
