# Source QA — al-kafi (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 1411 |
| blocks | 58942 |
| source → extracted chars | 9,234,765 → 9,234,783 (-0.0% lost) |
| print page markers | 4484 |
| footnote refs / bodies | 23350 / 23211 |

## Blocking (0)

- none

## Warnings (19)

- duplicate chapter title x8: اشارة
- duplicate chapter title x3: إشارة:
- duplicate chapter title x2: 99 - باب
- duplicate chapter title x5: الفهرس
- duplicate chapter title x8: تعريف مرکز
- duplicate chapter title x4: هوية الکتاب
- duplicate chapter title x5: باب آخر منه
- duplicate chapter title x4: باب (بدون العنوان)
- duplicate chapter title x4: باب
- duplicate chapter title x2: باب نادر
- duplicate chapter title x7: باب النوادر
- duplicate chapter title x3: هویة الکتاب
- duplicate chapter title x2: أبواب السفر
- duplicate chapter title x3: باب نوادر
- duplicate chapter title x2: باب الحمام
- 412 paragraph(s) shorter than 12 chars — check for fragments
- 8 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز
- 131 footnote reference(s) with no body (first: ch-006: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
