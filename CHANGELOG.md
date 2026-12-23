# Changelog

Every new testing technique or bug class discovered in real project work is
added to the script and recorded here, newest first.

## 1.0.0 - 2026-12-23

- First public release: 26 sections, 640 lines.
- Distilled from a full ERP bug hunt that found 84 bugs (5 Critical, 28 High,
  41 Medium, 7 Low), including picker silent truncation (`slice(0,50)`),
  save-opens-preview, repeat document conversion, double-submit duplicates,
  voucher over-allocation, permission holes from the frontend, scroll and
  spacing defects, and cross-device layout failures.
- Scope fixed: frontend only, plus the frontend link with backend and database
  as the user sees it. No backend core or database structure testing.
