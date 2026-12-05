# Technical Specification: Sheet Music Transposer

## Architecture & Stack

- **Orchestration & Scripts:** Bash (`sheet_music_transpose_workflow.sh`, `check_progress.sh`) and Python 3.8+ (`transpose_key_change.py`, `remove_key_change_complete.py`).
- **Python Libraries:** `pdf2image` (PDF rasterization), `oemer` (OMR to MusicXML), and `music21` (score parsing, merging, transposition, lyrics).
- **System Dependencies:** `poppler-utils` (required by `pdf2image`) and `musescore3` (headless MusicXML-to-PDF engraving); `remove_key_change_complete.py` docstring also cites `pytesseract` / `tesseract-ocr`.

## Key Modules & Data Flow

### Primary Bash Pipeline (`sheet_music_transpose_workflow.sh <input.pdf> [output_dir]`)

1. Converts `<input.pdf>` to `pages/page_XX.png` at 300 DPI.
2. Launches background `oemer` jobs (staggered by `sleep 10`) for pages `2..TOTAL_PAGES`, writing MusicXML to `musicxml/page_XX/` and logs to `logs/page_XX.log`.
3. Merges `musicxml/page_*/page_*.musicxml` measure-by-measure per part into `combined_score.musicxml`.
4. Transposes notes, chords, and `KeySignature` objects for `measure.number >= 20` by `-m2` into `transposed_score.musicxml`.
5. Exports `final_output.pdf` via `musescore3`.

### Python & Monitoring Scripts

- `transpose_key_change.py <input.musicxml> [output.musicxml] [start_measure]`: Standalone `music21` CLI transposing all parts from `start_measure` (default `20`) by `-m2`.
- `remove_key_change_complete.py <input.pdf> <output.pdf>`: All-Python pipeline using `/tmp/sheet_music_work`; replaces `ks.sharps >= 5` with `key.KeySignature(-4)`, transposes subsequent measures `-m2`, injects hardcoded Verse 1–2/refrain lyrics into `score.parts[:1]`, and runs `musescore3`.
- `check_progress.sh`: Polls `ps aux` and `/tmp/well_soul_musicxml/page_*/page_*.musicxml` across pages `02`–`12`.

## Build, Run & Test Commands

Run from `/home/pepper-pancoast/git/sheet-music-transposer`:

- **Install:** `sudo apt-get install -y python3-pip python3-venv musescore3 poppler-utils` and `pip install oemer pdf2image music21`
- **Bash Workflow:** `./sheet_music_transpose_workflow.sh "original_sheet_music/it_is_well.pdf" ./output`
- **Python Pipeline:** `python3 remove_key_change_complete.py original_sheet_music/it_is_well.pdf out.pdf`
- **Standalone Transpose:** `python3 transpose_key_change.py input.musicxml output.musicxml 20`
- **Monitor OCR:** `./check_progress.sh` (no automated test suite exists).

## Known Constraints

- **Compute & Disk Overhead:** `oemer` takes ~10–15 min/page (~2–3 hours for 11 pages) and requires 8GB+ RAM and 30GB+ free disk space.
- **Hardcoded Venv Path:** `sheet_music_transpose_workflow.sh` (lines 110, 154) and `remove_key_change_complete.py` (line 29) hardcode `sys.path.insert(0, '/tmp/music_env/lib/python3.12/site-packages')`.
- **Heredoc Quoting Bug:** In `sheet_music_transpose_workflow.sh` (lines 108, 152), single-quoted `<< 'EOF'` heredocs prevent shell expansion of `$OUTPUT_DIR`, `$KEY_CHANGE_MEASURE`, and `$TRANSPOSE_INTERVAL` inside the Python blocks.
- **Hardcoded Monitor & Lyrics:** `check_progress.sh` hardcodes `/tmp/well_soul_musicxml` and `TOTAL=11`; `remove_key_change_complete.py` embeds `"It Is Well With My Soul"` lyrics and leaves `in_modulation = True` permanently after the first `>= 5`-sharp key signature.
