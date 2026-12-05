# Monipix: Watermark Remover — Authorized Cleanup Recipes

## 1. Old Camera Date Stamp Removal (User-Owned Family Photo)
- Call `upload_image_for_cleanup` on the scanned or digital family photo.
- Call `remove_watermark` with `mark_type: "date_stamp"`, `position_hint: "bottom_right"`, `preserve_detail: "high"`, `rights_confirmed: true`.

## 2. Own Client Proof "DRAFT" Overlay Cleanup
- Upload the original owned proof via `upload_image_for_cleanup`.
- Call `quote_watermark_removal` first with `mark_type: "draft_mark"`, `position_hint: "center"` (or `"tiled"`), then `remove_watermark` once confirmed.

## 3. Own Camera / Device Corner Badge Cleanup
- Call `remove_watermark` with `mark_type: "corner_logo"`, `position_hint: "bottom_left"`, `preserve_detail: "high"`.
