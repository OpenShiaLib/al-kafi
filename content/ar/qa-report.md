# Source QA — al-kafi (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 1676 |
| blocks | 26233 |
| source → extracted chars | 6,441,737 → 6,441,784 (0.0% lost) |
| print page markers | 4484 |
| footnote refs / bodies | 23223 / 23206 |

## Blocking (0)

- none

## Warnings (21)

- duplicate chapter title x7: إشارة:
- duplicate chapter title x2: 99 - باب
- duplicate chapter title x6: الفهرس
- duplicate chapter title x8: تعريف مرکز
- duplicate chapter title x4: هوية الکتاب
- duplicate chapter title x5: باب آخر منه
- duplicate chapter title x5: باب (بدون العنوان)
- duplicate chapter title x5: باب
- duplicate chapter title x2: باب نادر
- duplicate chapter title x7: باب النوادر
- duplicate chapter title x3: هویة الکتاب
- duplicate chapter title x2: محتویات الکتاب
- duplicate chapter title x2: أبواب السفر
- duplicate chapter title x2: كتاب الجهاد
- duplicate chapter title x2: كتاب المعيشة
- duplicate chapter title x3: باب نوادر
- duplicate chapter title x2: باب الحمام
- 181 paragraph(s) shorter than 12 chars — check for fragments
- 110 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز
- 17 footnote reference(s) with no body (first: ch-531: ['5'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
