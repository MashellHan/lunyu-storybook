# Lunyu Storybook · 动画书

English | [简体中文](./README.md)

**The Analects (*Lunyu*)** — Animated Book Catalog & Interactive Picture Book for Children

Designed for children around age 3 and parents reading alongside them. The home page navigates across all 20 books of *The Analects*; clicking *Xue Er* (学而) opens the full 16-chapter catalog to select individual chapters (the home page no longer lists the opening chapter *Xue Er Shi Xi Zhi* separately). All 16 chapters of *Xue Er* are live with full classical text, Pinyin, real voice narration, interactive characters, plain-language paraphrases for all 72 passages, and 163 word/phrase annotations aligned to the existing pagination. The remaining books stay unplayable and do not imply the entire text has been produced. This media batch was published under Mengxiong's fixed "deploy all directly" [release authorization](docs/xue-er-release-authorization.md); human audio review remains unconfirmed. See the [annotations implementation record](docs/annotations-build.md) for the current release and verification, and the [chapter-by-chapter record](docs/xue-er-build.md) for the initial 16-chapter launch.

Chapter 1 keeps the finalized audio from the original three-sentence demo with the "子曰" prefix added. Teacher Elephant leads the reading while Rabbit, Cat, and Dog repeat after him. Press ■ at any time to stop the automated sequence and tap characters or sentences directly, or press ⏸ to freeze audio, timeline, and animation and resume later.

Pure static pages (no framework, no runtime dependencies, no CDN): loaded chapter-by-chapter online, and delivered offline as an index plus self-contained HTML per chapter.

- Live home page: https://lunyu-picturebook.mxhan.workers.dev (published *Xue Er* passage annotations on 2026-11-03 15:20:55 UTC; version `72de80fb-d111-41e1-959d-41fd77f592ca`, Worker `lunyu-picturebook`, GitHub repo [MashellHan/lunyu-storybook](https://github.com/MashellHan/lunyu-storybook)).
- Home page copy is limited to title, book names, required numbering, and real chapter entries. The original demo retains its title and three-sentence text + Pinyin; chapters paginate continuously with complete text, per-character Pinyin, and matching annotations. Reading pages keep "我们再来一遍吧" and animal sound effects, icon-only controls, and a single ▶ start button.
- Current delivery: [annotations implementation record](docs/annotations-build.md); previous chapter and home page verifications: [Xue Er build record](docs/xue-er-build.md) and [homepage build record](docs/homepage-build.md); future expansion: [full-book plan](docs/full-book-plan.md).

## Quick Start

Building requires Node.js ≥ 20 plus `ffmpeg` and `ffprobe` on `PATH`. The build validates audio decodability and verifies that timelines match measured durations; browser pages themselves have none of these runtime dependencies.

```bash
npm ci                             # Install locked local dev dependencies: wrangler, @playwright/test
npm run build                      # src/ + assets/ -> public/, verifying chapter and media integrity
npm run serve                      # http://127.0.0.1:4173 (or npm run dev for wrangler dev)
```

Local home page is `http://127.0.0.1:4173/`, and Chapter 1 deep link is `http://127.0.0.1:4173/learn/xue-er/1/` (supports direct load and refresh). The home page never embeds or prefetches chapter audio.

Both the [live *Xue Er* volume catalog](https://lunyu-picturebook.mxhan.workers.dev/learn/xue-er/) and [local production preview](http://127.0.0.1:4173/learn/xue-er/) expose all 16 chapters. The annotated build was checked in real Chromium across all 16 chapters, 26 pages, and 72 passages for paraphrases, glossary terms, original text, and Pinyin; all 16 live chapter HTTP responses match local build artifacts byte-for-byte — see [local check](build/xue-er-annotations/local-ui.json) and [live check](build/xue-er-annotations/live-ui.json). Other chapters lacking audio, failing technical checks, or without release authorization remain closed.

Offline bundle: `npm run build:single` outputs `dist/index.html` (full-book index), `dist/xue-er.html` (volume catalog), `dist/index-single.html` (complete Chapter 1), and `dist/xue-er-02.html` through `xue-er-16.html`. Keep these files in the same directory to navigate from the index to each chapter and back; each chapter HTML embeds its own images, audio, and scripts for standalone offline reading. The current 16 chapters enter the offline bundle under this batch's fixed authorization while keeping the default listening-review gate and all technical checks intact.

Local rehearsal of all 16 chapters / 26 pages with real media:

```bash
node scripts/build.mjs --rehearsal  # Writes only to build/xue-er-rehearsal/, leaving production untouched
node scripts/serve.mjs --rehearsal  # Binds only to http://127.0.0.1:4175
```

Open the [16-chapter rehearsal catalog](http://127.0.0.1:4175/xue-er.html) and try [Chapter 3](http://127.0.0.1:4175/xue-er-03.html) or [Chapter 15](http://127.0.0.1:4175/xue-er-15.html). Supports real titles, lead/repeat reading, pagination, and tap interaction; each chapter HTML is self-contained and can also be opened offline. Pages clearly mark local rehearsal and stay separate from production bundles; playback does not constitute human listening approval.

Static development preview can still be built to `build/xue-er-preview/` via `node scripts/build.mjs --preview` for text, Pinyin, and scene checks (no audio, read button disabled). `--preview` and `--rehearsal` cannot be combined.

If a proxy is missing locked packages, restore original packages per the [dependency recovery notes](docs/homepage-build.md#本次依赖恢复) without modifying the lockfile or upgrading dependencies.

## Tests

```bash
npx playwright install chromium    # First time only; skip if system Chrome exists or set CHROME_PATH
npm test                           # Build site + offline bundle + local server + Playwright regression
npm run test:live                  # Live-site subset; local-only specs are skipped by config
```

Full `npm test` on the current annotated release passed **73 tests, 0 failed, 0 skipped, exit 0**, with all 50 code, config, and content inputs unchanged before and after — see [test result](build/xue-er-annotations/npm-test-result.json). Coverage includes 72 passage annotations and pagination mapping, selecting annotations without triggering narration, no-script and offline fallbacks, volume navigation, lead/repeat narration, 4-character interaction, pause/stop cancellation, full text and Pinyin, 6-viewport layout and intro play button, `reduced-motion`, real media with word-level highlighting, and fixed-authorization boundaries.

Post-deploy `npm run test:live` recorded **30 passed, 0 failed, 43 local-only specs skipped by config, exit 0** — see [live test result](build/xue-er-annotations/live-tests-result.json). This is not a 73-test full live run. An independent browser pass also verified all 26 annotation pages, tap-to-read, mobile/tablet intro play buttons, and no-script fallback — see [live UI record](build/xue-er-annotations/live-ui.json). Historical results from the initial 16-chapter launch and homepage navigation fixes remain in [Xue Er build record](docs/xue-er-build.md) and [homepage build record](docs/homepage-build.md).

If Chromium is already cached locally, set `CHROME_PATH` to the executable path to avoid re-downloading.

New voiceovers use the [isolated batch tool](docs/tts/xue-er-batch-interface.md): `.venv/bin/python scripts/tts/batch.py` only validates approved manifests offline by default and does not call external APIs. `.venv/bin/python -B scripts/tts/test_batch.py` verifies the pipeline with temp directories, a mocked SDK, and local `ffmpeg`, leaving legacy v5 assets, global audio indexes, and approved SSML untouched. All 235 approved lines were synthesized into 290 candidate clips; 23 tool regressions and independent media technical review passed; actual billing has not been reconciled yet.

Local auditioning: [Batch A (37 clips)](http://127.0.0.1:4174/?batch=batch-a) · [Batch B (253 clips)](http://127.0.0.1:4174/?batch=batch-b). Filter by chapter or character or play sequentially (bound to `127.0.0.1` only). Mengxiong previously deferred auditioning and then explicitly authorized deploying this batch directly — see [feedback & fixed file set](docs/tts/xue-er-listening-status.md). Generation, autoplay, and release authorization do not count as human listening review. The authorization applies strictly to the fixed 16 chapters and current media and does not transfer to future replacements or additions.

## Deployment

```bash
npx wrangler whoami                # Verify Cloudflare login (otherwise run: npx wrangler login)
npm run check:deploy               # Build + wrangler deploy --dry-run
npm run deploy                     # Build + test + wrangler deploy
```

Configured in `wrangler.jsonc` (Worker `lunyu-picturebook`, `assets.directory = ./public`, no Worker script). This release reused the fully tested build artifacts, passing `--env-file /dev/null` to Wrangler so it does not load the Azure `.env`. Both [dry-run](build/xue-er-annotations/dry-run-result.json) and [actual deploy](build/xue-er-annotations/deploy-result.json) exited 0, uploading 16 annotated chapter HTML files as version `72de80fb-d111-41e1-959d-41fd77f592ca` and passing live verification. Home page, volume catalog, text, Pinyin, scenes, and media remain byte-identical; human listening status is unchanged and future new media cannot inherit this exception.

## Directory Layout

```
src/            home.html / home.css / home.js (home page), catalog.json (volumes & live entries)
                volume.html / volume.css (volume catalog), chapter-media.json (media references)
                index.html / styles.css / app.js (playback & animations)
                chapter-player.js / chapter.css (multi-chapter pagination & scenes), _headers
assets/img/     Production character layers (640px WebP) + icon.png
assets/audio/   Production narration & SFX mp3 + timings.json (per-character karaoke timings)
assets/source/  Source assets for regeneration: characters/ (lossless WebP), sfx/ (CC0 recordings), tts-raw/ (Azure raw output + word boundaries)
assets/CREDITS.md  Asset attributions & licenses (copied to live /CREDITS.md)
scripts/        build.mjs, serve.mjs; image/, tts/, sfx/ asset pipelines (Python, see docs/)
tests/          Playwright specs
skills/         Reusable practices: image gen, layered animation, Azure TTS, CC0 SFX, deploy, herdr team (see skills/README.md)
docs/           Architecture, characters & voices, polyphones, animation spec, asset/audio pipelines, licensing, known issues & roadmap
```

`public/` and `dist/` are build artifacts and are not committed (see [docs/architecture.md](docs/architecture.md#构建产物为什么不提交)).

## Documentation

- [Architecture: scene flow / state machine / timeline](docs/architecture.md)
- [Homepage implementation & verification](docs/homepage-build.md) · [Homepage design](docs/design/homepage.md) · [Full-book plan](docs/full-book-plan.md)
- [Passage annotations build & verification](docs/annotations-build.md) · [Annotation sources & choices](docs/content/xue-er-annotations.md) · [Herdr content & visual review](docs/reviews/xue-er-annotations.md)
- [Characters & voices (Azure voices & SSML)](docs/characters-and-voices.md) · [Polyphone handling](docs/polyphones.md)
- [Animation specification (impeccable / hallmark)](docs/animation.md)
- [Image pipeline (including Copilot image gen)](docs/asset-pipeline.md) · [Audio pipeline](docs/audio-pipeline.md)
- [Skills: how it was built (image / animation / TTS / SFX / deploy / herdr team)](skills/README.md)
- [Credits & licensing](docs/credits-and-licensing.md) · [Known issues & roadmap](docs/roadmap.md)
- Conventions for AI agents / contributors: [AGENTS.md](AGENTS.md)

## License

- **Code** (`src/`, `scripts/`, `tests/`, config files): [MIT](LICENSE), © 2026 Mengxiong Han.
- **Assets are not MIT** — see [assets/LICENSE.md](assets/LICENSE.md):
  - Character illustrations (generated for this project) and prompts: All rights reserved unless stated otherwise;
  - Voice narration: synthesized via Azure Speech, subject to Azure Terms of Service, All rights reserved;
  - Animal sound effects: CC0 1.0, per-file credits in [assets/CREDITS.md](assets/CREDITS.md).
