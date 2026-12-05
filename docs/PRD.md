# Product Requirements Document: Sheet Music Transposer

## Purpose & Target User

Sheet Music Transposer is an automated batch Optical Music Recognition (OMR) and score-transposition workflow for choir directors, church musicians, and accompanists who need to remove unwanted mid-piece key modulations from multi-page sheet music PDFs.

### Primary Use Case

It was created for `"It Is Well With My Soul"` (`original_sheet_music/it_is_well.pdf`), which begins in F minor (4 flats) and modulates up a semitone to F# major (6 sharps) at measure 20, transposing the modulated section down so the entire piece remains in F minor.

## Core Capabilities

### PDF-to-MusicXML Pipeline

- **Rasterization:** Converts multi-page PDFs into 300 DPI PNG pages (`pdf2image`), treating page 1 as a cover sheet.
- **Parallel Batch OMR (`oemer`):** Extracts MusicXML notation from all music pages (`pages 2–12`) in staggered background jobs.
- **Score Assembly (`music21`):** Combines per-page MusicXML parts (e.g., SA, Men, Piano RH, Piano LH) sequentially into a single unified score.

### Key-Change Removal (Two Modes)

- **Measure-Threshold Mode (`sheet_music_transpose_workflow.sh`, `transpose_key_change.py`):** Transposes notes, chords, and key signatures down one minor second (`-m2`) from `start_measure` (default `20`) onward.
- **Key-Signature Mode (`remove_key_change_complete.py`):** Detects `>= 5`-sharp key signatures, replaces them with F minor (`KeySignature(-4)`), transposes modulated measures by `-m2`, and populates vocal lyrics on part 1.

### Engraving & Job Monitoring

- Exports the final MusicXML score to printable PDF via `musescore3`.
- Provides `check_progress.sh` to report active `oemer` processes, completed page counts, and estimated time remaining during multi-hour runs.

## Non-Goals / Guardrails

- **Not a Real-Time or Interactive Editor:** Built for unattended/overnight CLI batch execution; manual cleanup of OMR misreads is expected afterward in MuseScore.
- **Cover Page Exclusion:** Deliberately skips `page_01.png` during OCR to avoid feeding title artwork into `oemer`.
- **Arrangement-Specific Defaults:** Default start measure (`20`), `-m2` interval, and embedded lyrics target `"It Is Well With My Soul"`.

## Success Metrics

- **OCR Completion Rate:** `11/11` music pages (`pages 2–12`) convert from PNG to valid MusicXML without `oemer` failures.
- **Harmonic Consistency:** All modulated measures across vocal and piano parts transpose cleanly from F# major (6 sharps) to F minor (4 flats) and export cleanly via `musescore3`.
