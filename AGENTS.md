# Shockwave — Project Context (Level 1)

> **Local path:** `C:\Users\dzam\Desktop\VibeCoding\Shockwave`<br>
> **Stack:** Python 3.12+, ONNX Runtime (`onnx-asr`), GigaAM v4/v3, Parakeet, Faster-Whisper, Vosk, SoundDevice, Win32 API (`RegisterHotKey`), Tkinter, PyInstaller<br>
> **Interpreter:** `.\venv\Scripts\python.exe`<br>
> **Application version:** `1.3.0`<br>
> **Configuration:** `config/config.ini` (required working file, gitignored), `config/config.example.ini` (template with `<placeholders>`), `config/prompts/*.md` (system prompts)

---

## 1. Purpose and features

Local, hands-free voice dictation for Windows, running in the background:

1. **Hands-free activation (Vosk):** Background wake-word recognition. Set the trigger with `wake_word` under `[Wake]` in `config.ini`. The recognized trailing stop word is removed from the transcript.
2. **System hotkey:** Native Win32 `RegisterHotKey`, default `Ctrl + Space`, designed to survive sleep and screen locking. Configure `hotkey` under `[Recording]`.
3. **Speech recognition (STT):**
   * **GigaAM v4 (`gigaam-v4-e2e-rnnt`, default for `ru`):** ONNX Runtime through `onnx-asr`. Russian and English, with punctuation and casing. `gigaam-v4-e2e-ctc` and GigaAM v3 names such as `gigaam-v3-e2e-rnnt` are also accepted. GigaAM v4 weights live in `models/gigaam-v4`; GigaAM v3 weights live in `models/gigaam`.
   * **Parakeet (`nemo-parakeet-tdt-0.6b-v3`, default for `multi`):** ONNX Runtime through `onnx-asr`. `multi_recognition_model` accepts a Parakeet or Whisper name; a GigaAM name there is rejected and Parakeet is used.
   * **Whisper (`large-v3-turbo`):** optional `multi` engine through `faster-whisper` on CPU in `int8`; the language comes from `whisper_language`. Known names are `large-v3-turbo`, `large-v3`, `medium`, `small`, `base`, and `tiny`.
   * **Lazy loading:** Load the selected STT model on first use. An idle watchdog unloads it after `model_idle_timeout` seconds (default 300; 0 disables unloading). Asynchronous preloading starts when recording begins. Switching the radio button unloads the previous model lazily when the next recording needs it.
   * **Pause detection:** Long GigaAM and Parakeet recordings are split at pauses when the Silero VAD model is available; otherwise the full recording is processed.
4. **LLM processing** (OpenAI-compatible endpoint, `[LLM]` in `config.ini`):
   * `LLM norm`: normalize punctuation and technical terminology. Runs only when no other text mode is selected.
   * `Idea`: structure spoken thoughts into a draft, extracting the main idea and removing filler while preserving the author's voice.
   * `AI task`: turn dictated speech into a clear, structured AI prompt.
   * `mk Post`: turn dictated speech into one ready-to-publish social-media post.
   * `to EN`: translate into English. `AI task` + `to EN` produces `AI task (EN)` in one request; `Idea` + `to EN` produces `idea_en`; `mk Post` + `to EN` produces `mk_post_en`.
   * `Idea`, `AI task`, and `mk Post` are mutually exclusive. Combined modes use their own single prompt; `LLM norm` does not add a separate step when another text mode is selected.
   * Connection values come only from `[LLM]` in `config/config.ini`. A blank model uses `gemini-3.5-flash`. `[LLM Normalize]` is used only when `LLM norm` is selected alone. Environment files are not read.
   * HTTP is allowed only on loopback. External servers require HTTPS. Redirects (3xx) are rejected. Guardrail phrases detect provider warnings such as deprecation or model-not-found responses.
5. **Interface:** Borderless 340×102 Tkinter floating widget with a 32×32 px radar and 5×5 LED matrix, nine toggles in three rows (`LLM norm`, `to EN`, `clip+` / `wake`, `alert`, `paste` / `AI task`, `Idea`, `mk Post`), `RU`/`ML` model buttons, a countdown timer, and a system tray icon. Legacy interface language settings are ignored.
6. **Recording watchdog:** After `warn_record_seconds` (default 150), the radar flashes red. At `max_record_seconds` (default 180), recording stops automatically.
7. **Glossary:** `glossary.txt` replacements are applied after recognition and before LLM processing. The file is reloaded automatically when its modification time changes.

---

## 2. Key files

* `src/launcher.py`: Entry point. Print the ANSI banner, read the configured engine, call `model_manager.ensure_configured_model()`, then start `main.WinVoiceApp`.
* `src/main.py`: Coordinate components, UI command queue, recording, LLM processing, clipboard output, and resource cleanup on exit.
* `src/audio_engine.py`: SoundDevice capture, frame buffer, lazy loading/unloading for GigaAM/Parakeet (ONNX via `onnx_asr`) and Whisper (`faster-whisper`), Silero VAD, idle watchdog, and transcription.
* `src/wake_word.py`: Queue audio chunks for a background Vosk recognition thread and invoke `on_wake_callback`. Controls: `enable`, `disable`, `pause_mic`, `resume_mic`.
* `src/model_manager.py`: Check and download the configured speech models from Hugging Face Hub: GigaAM v4 (`istupakov/gigaam-v4-onnx`), GigaAM v3 (`istupakov/gigaam-v3-onnx`), Parakeet (`istupakov/parakeet-tdt-0.6b-v3-onnx`), Whisper, and Silero VAD. Offer y/n downloads when assets are missing.
* `src/llm_normalizer.py`: `_processing_steps()` selects one request per selected mode; `_apply_step()` sends it. Validate TLS, loopback, and redirect restrictions. Return `NormalizationResult(text, succeeded, warning)`.
* `src/hotkey_manager.py`: Win32 `RegisterHotKey`, with the `keyboard` library as fallback.
* `src/ui.py`: Tkinter floating overlay using `overrideredirect`. Animate the radar every 35 ms with a rotating sweep and fading trail. Three rows of checkboxes: `LLM norm`, `to EN`, `clip+`; `wake`, `alert`, `paste`; `AI task`, `Idea`, `mk Post`. Include `RU`/`ML` buttons and a countdown timer. `WS_EX_TOOLWINDOW` keeps the widget off the taskbar; call `enforce_topmost` every ten queue ticks (about one second).
* `src/tray_manager.py`: Tray icon, show-widget/show-console/hide-console/exit menu, and console visibility controls.
* `src/glossary.py`: Apply `glossary.txt` replacements and reload when the file modification time changes.
* `src/typer.py`: Copy finished text using `pyperclip`. With `clip_prepend=True`, prepend it above existing clipboard content using `\n\n`. With `auto_paste=True`, send `Ctrl+V` after copying to paste into the active input field.
* `src/config.py`: Read INI settings, environment fallback, and defaults. Sections: `[Recording]`, `[Recognition]`, `[Wake]`, `[Text]`, `[LLM]`, `[LLM Normalize]`, `[Prompts]`, `[Widget]`, `[Sound]`, `[Console]`. `save_setting()` writes atomically through a temporary file. `get_prompt()` checks `[Prompts]`, Markdown prompt files, then built-in defaults.
* `src/single_instance.py`: Enforce a single running process using a named Windows mutex.
* `start.bat`: Launch using the virtual environment.
* `build.bat`: Build the executable using PyInstaller.
* `make_shortcuts.py`: Create `Shockwave.lnk`.
* `tests/`: Unit and regression tests (`python -m unittest discover -s tests`).

---

## 3. Configuration sections and key settings

| Section | Setting | Default | Description |
|---------|---------|---------|-------------|
| `[Recording]` | `hotkey` | `ctrl+space` | Global hotkey |
| `[Recording]` | `max_record_seconds` | `180` | Recording auto-stop |
| `[Recording]` | `warn_record_seconds` | `150` | Red radar warning |
| `[Recognition]` | `ru_recognition_model` | `gigaam-v4-e2e-rnnt` | GigaAM model for `ru` (v4 or v3 names) |
| `[Recognition]` | `multi_recognition_model` | `nemo-parakeet-tdt-0.6b-v3` | Parakeet or Whisper model for `multi` |
| `[Recognition]` | `recognition_mode` | `ru` | Selected radio button: `ru` or `multi` |
| `[Recognition]` | `whisper_language` | `en` | Whisper language code, or `auto` |
| `[Recognition]` | `gigaam_quantization` | `int8` | ONNX precision for GigaAM and Parakeet: `int8` or `float32` |
| `[Recognition]` | `onnx_optimize_memory` | `true` | Keep ONNX Runtime from reserving a large arena |
| `[Recognition]` | `model_idle_timeout` | `300` | Idle seconds before unloading; 0 disables unloading |
| `[Wake]` | `wake_word` | `shockwave` | Trigger phrase |
| `[Wake]` | `vosk_model` | `ru` | Wake-word Vosk model: `ru` or `en` |
| `[Text]` | `llm_norm` | `false` | Normalize punctuation (standalone only) |
| `[Text]` | `to_en` | `false` | Translate into English |
| `[Text]` | `clip_prepend` | `false` | Prepend above clipboard content |
| `[Text]` | `wake` | `true` | Enable wake-word detection |
| `[Text]` | `alert` | `true` | Text-ready notification |
| `[Text]` | `auto_paste` | `false` | Paste into the active input field |
| `[Text]` | `ai_task` | `false` | Generate an AI prompt |
| `[Text]` | `idea` | `false` | Structure ideas |
| `[Text]` | `mk_post` | `false` | Write a social-media post |
| `[LLM]` | `endpoint` | `""` | OpenAI-compatible API URL |
| `[LLM]` | `model` | `gemini-3.5-flash` | LLM model |
| `[LLM]` | `api_key` | `""` | API key |
| `[LLM]` | `timeout` | `25` | Request timeout in seconds |
| `[LLM Normalize]` | `endpoint`, `model`, `timeout`, `api_key` | follows `[LLM]` | Used only when `LLM norm` is selected alone |
| `[Widget]` | `position` | `bottom-right` | Widget position: `bottom-right`, `bottom-left`, or `top-center` |
| `[Widget]` | `opacity` | `0.85` | Widget opacity |
| `[Widget]` | `ui_bg_color` | `#3b274d` | Widget background color |
| `[Widget]` | `ui_grip_color` | `#2c1c3b` | Darker widget color |
| `[Sound]` | `startup_sound` | `true` | Megatron startup greeting |
| `[Console]` | `cli_title_color`, `cli_quote_color`, `cli_*_pad` | see `src/config.py` | Startup banner colors and spacing |

Legacy `language` and `APP_LANGUAGE` settings are ignored.

Prompt priority: `[Prompts]` in `config.ini`, then `config/prompts/*.md`, then built-in defaults.
Prompt files: `normalization.md`, `translate_en.md`, `ai_task.md`, `ai_task_en.md`, `idea.md`, `idea_en.md`, `mk_post.md`, `mk_post_en.md`.

---

## 4. Launch and build commands

```bat
start.bat
rem Or launch directly:
python src/launcher.py
rem Run the tests:
python -m unittest discover -s tests
rem Build the distribution:
build.bat
```

---

## 5. Project invariants

1. **Configuration separation:** `config/config.ini` is required and gitignored. Copy `config/config.example.ini`, which uses `<placeholders>`. Do not read `config/.env` or environment variables. Store prompt text in `config/prompts/*.md`.
2. **Model routing:** `ru` always uses `ru_recognition_model` (GigaAM only); `multi` uses `multi_recognition_model` (Parakeet or Whisper only). GigaAM v4 files go to `models/gigaam-v4`, GigaAM v3 files to `models/gigaam`. Downloads never rewrite `config.ini`.
3. **Clipboard behavior:** `typer.py` copies text and optionally sends `Ctrl+V` when `paste` is enabled. With `paste` disabled, no keys are sent. Never change the active window.
4. **LLM security:** Allow HTTP only on loopback; require HTTPS for external servers. Reject redirects (3xx). Never embed credentials in URLs.
5. **Exclusive modes:** `AI task`, `Idea`, and `mk Post` cannot be active together. Enabling one disables the others. `LLM norm` runs only when no other text mode is selected.
6. **Watchdog and concurrency:** `_audio_lock` (RLock) protects device operations; `lock` (Lock) protects state flags. Callback threads must not hold both simultaneously. `_recording_id` invalidates stale workers.
7. **Agent responses:** Reply concisely.
