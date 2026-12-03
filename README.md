# Chinese Teaching Video System

A production toolkit for Mandarin teachers and short-video creators. It turns a lesson topic into an editable project and assembles prepared clips into a vertical teaching video with subtitles and audio. It does not generate source media, create thumbnail images, or upload to YouTube.

[中文说明](README_CN.md) · [Production guide](docs/workflow_guide.md)

## Try the console without rendering

Open [`console/index.html`](console/index.html) from a local checkout in a fresh browser profile. Click **Load Demo Project**, then open **Script Engine** to inspect the built-in `谢谢 / Thank You` example. No installation, API key, or media files are required. The demo saves a project in that browser's local storage; use a fresh profile to keep it separate from existing work.

## Create and render a project

1. From the repository root, run `python3 scripts/generate_project.py` and enter the Chinese and English topic. The generator creates an editable project under `projects/`. It rejects an existing project with the same date and English topic instead of overwriting it.
2. Fill the template placeholders, finish the subtitles, and place the clips named in the edit manifest in the project's `raw_clips/`. Provide the media yourself; the scaffold contains directions for producing it, not the finished clips or thumbnail.
3. With FFmpeg and ffprobe installed, replace `YOUR_PROJECT` with the generated directory name and run:

   ```bash
   bash scripts/full_pipeline.sh YOUR_PROJECT
   python3 scripts/quality_check.py YOUR_PROJECT
   ```

   The pipeline normalizes the clips, cuts the timeline, burns subtitles, mixes audio, and adds the opening and closing clips when available. It writes `projects/YOUR_PROJECT/output/final_YOUR_PROJECT.mp4`. The quality checker fails when required files are empty, JSON is invalid, or the final video metadata is unavailable or invalid. YouTube upload and thumbnail creation are separate manual steps.

## Project Structure

```
├── config/             # Brand configuration and character sheets
├── console/            # Web-based project management console
├── docs/               # Guides and documentation
├── projects/           # Generated video projects (10-file standard)
├── scripts/            # Automation scripts (Python + Bash)
└── templates/          # Templates for briefs, scripts, shotlists, etc.
```

## Each Project Contains

| # | File | Purpose |
|---|------|---------|
| 01 | `01_brief.md` | Topic brief and teaching objectives |
| 02 | `02_script.json` | Structured script with timing |
| 03 | `03_shotlist.csv` | Shot-by-shot production list |
| 04 | `04_character_sheet.md` | Character design reference |
| 05 | `05_image_prompts.md` | AI image generation prompts |
| 06 | `06_video_prompts.md` | AI video generation prompts |
| 07 | `07_subtitles.srt` | Subtitle file with timestamps |
| 08 | `08_voiceover.txt` | Voiceover script |
| 09 | `09_seo_package.md` | YouTube SEO metadata |
| 10 | `10_edit_manifest.json` | Final editing instructions |

## Docker

The image includes Python, FFmpeg, and CJK fonts. Build it from a clean working copy without unpublished media or credentials; the Dockerfile copies the build context. Override the default command to check an already-rendered project. Replace `YOUR_PROJECT` with the directory name:

```bash
docker build -t chinese-video-system .
docker run --rm --mount type=bind,source="$PWD/projects",target=/app/projects,readonly \
  chinese-video-system python scripts/quality_check.py YOUR_PROJECT
```

## Verification

GitHub Actions checks JavaScript and Bash syntax and runs the Node and Python tests on pushes to `main` and pull requests targeting `main`. It does not publish videos.

Local regression checks use Python's standard library and Node's test runner. Audio and editing tests skip if FFmpeg or ffprobe is unavailable:

```bash
python3 -m unittest discover -s tests -p test_regressions.py -v
python3 -m unittest discover -s tests -p test_audio_pipeline.py -v
python3 -m unittest discover -s tests -p test_batch_generation.py -v
python3 -m unittest discover -s tests -p test_edit_pipeline.py -v
node --test tests/test_console_security.cjs
```

The original test suite requires an existing pytest installation:
`python3 -m pytest tests/ -v`. There is no typecheck, lint, or build step for this
plain JavaScript console. CI checks JavaScript and Bash syntax directly.

Batch generation continues after a failed row and exits nonzero if any row
failed. It preserves existing projects and accepts CRLF or an unterminated last row.
The editor applies `start_trim` / `end_trim` as seconds in each source clip and
rejects invalid or out-of-range trims. It builds the body only; the final stage
adds optional brand clips once and supplies silence for clips without audio.
Transition metadata is currently reported as a warning and rendered as hard cuts.
Browser rendering and interaction checks must still run in a browser; the Node
tests exercise the real HTML render functions with an in-memory DOM substitute.

## Tech Stack

- **Python 3**: Project generation and quality checking
- **Bash + FFmpeg**: Video processing automation
- **HTML/CSS/JS**: Web console (pure frontend, no dependencies)
- **JSON/CSV/Markdown**: Data formats
