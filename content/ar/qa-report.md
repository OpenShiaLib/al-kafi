# Source QA — al-kafi (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 1676 |
| blocks | 57563 |
| source → extracted chars | 9,231,726 → 9,234,635 (0.0% lost) |
| print page markers | 4484 |
| footnote refs / bodies | 23395 / 23265 |

## Blocking (0)

- none

## Warnings (23)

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
- 292 paragraph(s) shorter than 12 chars — check for fragments
- 93 chapter(s) with <=2 blocks
- 8 chapter title(s) repeated as the chapter's first paragraph
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز
- 267 footnote reference(s) with no body (first: ch-005: ['11', '12', '13', '14'])
- 146 orphan footnote body(ies) (first: ch-005: ['2', '3', '4', '5'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
