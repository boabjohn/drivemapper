# drivemapper

Crawl a local drive or network share and produce a CSV tree map of files.

**Output columns:**
`filename, filesize, filetype, datemodified, pathterm-1, pathterm-2, ...`

## Features
- Handles Windows long paths via `\\?\` automatically
- Skips Windows-invalid names (e.g. `: * ? " < > |` or trailing dot/space)
- Optionally skips `.url` (SharePoint/OneDrive shortcuts) with `--skip-url`
- Avoids junction/reparse loops unless `--follow-symlinks` is set
- Consistent header: 2-pass scan to size `pathterm-*` columns

## Quick start (Windows PowerShell)
```powershell
python .\drivemapper.py "Q:\" -o "Q:\drivemap.csv" --skip-url
