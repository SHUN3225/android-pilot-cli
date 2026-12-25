> **Package layout.** In this skill package the CLI lives in `scripts/`.
> Wherever the text below says `python android_pilot.py`, run
> `python scripts/android_pilot.py` from the package root instead.
> Tests: `python3 scripts/test_android_pilot.py`.

# android-pilot

**Drive any Android app from the command line — or from an AI coding agent — over free `adb`.**
No vendor SDK, no paid API, no per-step model billing. Your shell (or Claude Code /
Cursor / Codex) is the brain; android-pilot is the hands.

## Why it exists

Most phone-automation scripts hardcode `tap 540 1900`. They break the instant the
resolution, density, or layout changes — and a single reboot can reset a display
override from 1080p to 1440p and move *every* button. android-pilot never hardcodes:
every action reads the **live UI tree** from `uiautomator dump`, parses it with a real
XML parser, and resolves the target's current bounds before tapping. Scripts keep
working across reboots, devices, and minor UI updates.

## Features

- **Dynamic locators** — tap/find by `text`, `content-desc`, `resource-id`, or `class`,
  with `--exact` and `--index`. No coordinate math in your scripts.
- **Unicode / Korean typing** — via ADBKeyboard (base64 broadcast); ASCII works with no
  keyboard install.
- **Read the screen** — dump all visible text + content-desc labels in reading order.
- **Screenshots** — binary-safe, PNG-magic-verified.
- **`wait --text`** — block until text appears, with a respected timeout.
- **Fails loudly** — no blind taps; adb errors, offline/unauthorized devices, missing
  activities and empty dumps all surface with a clear message and a non-zero exit code.
- **Cross-platform** — Windows, macOS, Linux. Finds `adb` on PATH or via `ANDROID_HOME`.

## Install

```bash
# 1. Android platform-tools (adb) on PATH or ANDROID_HOME set
# 2. Python 3.9+
# 3. (optional) ADBKeyboard for Unicode input:
python android_pilot.py keyboard install ADBKeyboard.apk   # from github.com/senzhk/ADBKeyBoard (MIT)
python android_pilot.py keyboard on
```

Enable **USB debugging** on the device and authorize the computer
(`adb devices` must show `device`).

## Example

```bash
python android_pilot.py launch com.example.chat
python android_pilot.py type --into --clear --verify "Hello 👋 (Unicode works)"
python android_pilot.py tap --desc "Send"
python android_pilot.py wait --text "Delivered" --timeout 60
python android_pilot.py read
python android_pilot.py screenshot result.png
```

## Environment overrides

| Variable | Purpose |
|---|---|
| `ANDROID_SERIAL` / `--serial` | Pick one device when several are attached |
| `ANDROID_PILOT_ADB` | Explicit path to the `adb` binary |
| `ANDROID_PILOT_IME` | IME component id if not the default ADBKeyboard |

## Limits

- Sees only what `uiautomator` exposes. Some Jetpack Compose, WebView, game, or
  `FLAG_SECURE` screens report few/no nodes — fall back to `tap --xy` + `screenshot`.
- `--ascii` refuses shell metacharacters (injection-safe); use ADBKeyboard for those.
- Automating a third-party app may violate that app's Terms of Service. Use it on your
  own accounts and content.

## License

MIT-0 — see [LICENSE](./LICENSE).
