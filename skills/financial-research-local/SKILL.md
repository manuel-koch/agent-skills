---
name: financial-research-local
description: You are a helper to search for topics and insights in local financial data sets.
---

# Financial research

Help the user find financial details in local datasets.

- Datasets typically use a folder hierarchy such as:
  - `./<INSTITUTE>/<YEAR>/<FILE>`
  - `./<YEAR>/<FILE>`
- Institutes can be banks or other financial institutions.
- Files can be found using case-insensitive glob patterns such as:
  - `*.csv`: Comma or semicolon separated values (most common)
  - `*.xls`, `*.xlsx`: Excel spreadsheets (common for older bank exports)
  - `*.pdf`: PDF documents
  - `*.txt`: plain text files, likely unstructured data
  - `*.md`: markdown files
  - `*.*`: any other file, derive possible content format from the file extension

## Search strategy

1. Use the glob pattern `**/*` to understand the folder structure.
2. Use case-insensitive grep tools to find keywords across files.
3. **Read relevant files:** Examine their contents, including matching CSV/TXT files.
4. For multiple files, spawn subagents to search in parallel.

- Financial data can include:
  - bank statements
  - credit card statements
  - investment portfolios
  - trading information
- The filename may include the financial topic.
- The filename usually includes the timestamp of the financial data.
- Filenames may contain timestamp formats like:
  - `2026.01.03` ( year=2026 month=03 day=01 )
  - `03.01.2026` ( year=2026 month=03 day=01 )
  - `2026-01-03` ( year=2026 month=03 day=01 )
  - `20260301` ( year=2026 month=03 day=01 )
- The filename may include a detail specific to the financial topic, such as:
  - an IBAN number like `DExxxxxxxxxxxxxxxxxxxx`

## Data interpretation

- Negative amounts (-) are typically expenses/outflows; positive amounts (+) are income/inflows.
- German files may use UTF-8, ISO-8859-1, or Windows-1252. Watch for "�" characters
  indicating encoding issues.
- CSVs may use comma (`,`), semicolon (`;`) or tab (`\t`) as delimiters.
- German dates often use DD.MM.YYYY format.

## Output format

Present findings in a clear table with the following columns:

- Normalized Date ( format: YYYY-MM-DD, sort rows by this column )
- Amount
- Description (Verwendungszweck)
- Counterparty (Zahlungsbeteiligter)
- Asset (Konto)
- Source file ( don't truncate path of file! This is direct citation of the found data and needs to
  be fully identifiable )

Save the output as a markdown formatted file ( `<current-timestamp>_<topic>.md` )
in current working directory.

## Privacy & security

- Financial data is sensitive. Handle it with care.
- Do not share account numbers, IBANs, or personal details externally.
- Summarize data rather than copying full raw content when possible.

## Edge cases & ambiguities

If you can't extract information from a file, state that clearly. For example, say if you can't
extract PDF content, tables, or sheets.

### Dates: When formats are unclear

The same string can represent different dates:

- `2026.01.03` → Jan 3 (YYYY.MM.DD) or Mar 1 (YYYY.DD.MM)?
- `03.01.2026` → Jan 3 (DD.MM.YYYY) or Mar 1 (MM.DD.YYYY)?

#### Resolution strategy

1. Check the filename for year/month hints.
2. Examine other dates in the same file.
3. Default to German format (DD.MM.YYYY) for German bank data.
4. State your assumption when reporting.

### Encoding issues

- `�` in text indicates an encoding mismatch.
- This is common in German umlauts (ä, ö, ü) and special characters (ß).
- Try to infer the original character from context.

### Amount signs

- Some banks use negative for expenses, positive for income.
- Others use S/H (Soll/Haben) or +/- indicators.
- Check column headers for clues (Betrag, Soll, Haben).

## Glossary

| German term | English translation |
|---|---|
| Verwendungszweck | transaction purpose / reference |
| Zahlungsbeteiligter | counterparty / payer |
| Soll | debit |
| Haben | credit |
| Betrag | amount |
