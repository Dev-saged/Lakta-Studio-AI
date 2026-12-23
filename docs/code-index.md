# code-index (يُولَّد تلقائياً — لا تقرأه كاملاً)

> الاستعمال: `Grep "اسم_الرمز" docs/code-index.md` ثم Read بنطاق أسطر من الملف الناتج.

<!-- repomap:auto:start (tools/repomap.py — لا تعدّل يدوياً) -->
## Code index (auto)
> 42 ملفاً · 8526 سطراً. للتفاصيل: Grep باسم الرمز ثم Read بنطاق أسطر، لا تقرأ الملفات الكبيرة كاملة.
> الأكبر: index.html 1984 · server.py 745 · pipeline.py 457 · templates.py 430 · env.py 309 · director.py 305 · jobs.py 282 · render.py 268

### ./
- CLAUDE.md (54)
- README.md (256)
- config.py (83)
- run.py (126): main
- version.json (1)
### .github/workflows/
- repomap.yml (41)
- unpack-zip.yml (79)
### deploy/
- relay-worker.js (29)
### docs/
- repo-map.md (82)
### lakta/
- __init__.py (1)
- audio.py (240): segment, duration, fit, separate, mix, add_sfx, analyze_music +1
- backup.py (130): mode, restore, snapshot, schedule, info
- captions.py (242): chunks, ordinals, find_phrase, build, shift, font_family
- compose.py (134): canvas, build
- covers.py (260): pick_frames, make
- director.py (305): client, friendly, list_models, resolve, test_key, ask_json, pick_clips +7
- edit.py (143): segments, with_cold_open, subdivide, zooms, snap_beats, total, remap +1
- env.py (309): Env, secret, Settings, ensure, Cancelled, run, ffprobe +4
- fonts.py (88): static, fetch_google
- ingest.py (163): cookies_path, find_trend, search_videos, download, local_file, describe
- jobs.py (282): Store, Worker, Job
- kits.py (43): load, act
- motion.py (38): assets, cues
- notify.py (79): safe_name, Telegram
- package.py (78): entries, write_zip, telegram_bundles
- pipeline.py (457): steps_for, voice_label, Pipeline, deliver_again
- reframe.py (239): Detector, scenes, plan, rescale, expr, x_at
- relay.py (25): fixed_url, publish
- render.py (268): has_filter, stab_prep, smooth_zoom_ok, hex_color, clip, bumper, light_copy +1
- script.py (73): normalize, write, from_text
- selftest.py (95): run_topic, run
- server.py (745): App, app_jobs, norm_key, handler, Server, serve
- stock.py (185): ProviderError, search, fetch, credits, test
- templates.py (430): tpl_conf, cta_text, design, geometric, ornament_spec, make_ornament, ornament +7
- thumbs.py (114): part_word, best_frame, make
- transcribe.py (169): extract_audio, peaks, preload, whisper, from_vtt, transcribe, regroup
- tunnel.py (42): start
- voice.py (142): edge, gemini, synth, align, preview, voices
- watch.py (110): Watcher
### tools/
- repomap.py (151): files, symbols, build, main
### web/
- index.html (1984)
- sw.js (11)
<!-- repomap:auto:end -->
