# Reverse Engineering Values (WCM-COM)

Generated from live WebUI + script analysis (read-only) on 2026-02-21.

## Files

- `RE_FULL_LIST_SCHEMA.tsv` (full list, 103 rows)

## Columns

- `script`
- `P`
- `text_id`
- `word_keys`
- `name`
- `dom_id`
- `weishaupt_id`
- `unit`
- `method`
- `mtype`
- `bus_expr`
- `index`
- `prot`
- `coco_address`
- `sample_value`

## Notes

- `dom_id` (e.g. `idT012A`) is UI DOM reference, often hex-like.
- `weishaupt_id` is the COCO telegram infonr (`telegramm[][3]`).
- `sample_value` is a momentary example value from live readout.
- For dynamic bus references (`u8CurrentBuskennung`), sample reads used default context (typically HK1/bus=1 for Heizkreis scripts, bus=0 for Wärmeerzeuger scripts).
