# Source QA — hilyat-al-muttaqin (fa)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 205 |
| blocks | 11672 |
| source → extracted chars | 1,059,023 → 1,059,024 (-0.0% lost) |
| print page markers | 827 |
| footnote refs / bodies | 3331 / 3331 |

## Blocking (0)

- none

## Warnings (4)

- duplicate chapter title x16: اشاره
- 102 paragraph(s) shorter than 12 chars — check for fragments
- 1 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست مطالب; فهرست منابع

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
