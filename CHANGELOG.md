# Changelog

## 0.1.4 (2026-12-13)

- Agrees with Vois Studio 2.7.0. See the [Vois Studio changelog](https://vois.so/changelog?utm_source=github&utm_medium=speech-endpoint&utm_campaign=oss). For the server, these did not change: the flags of `tts generate` and `voice list`, the WAV output and the exit codes. The `data.reason` values and the voice IDs also did not change.
- Vois Studio 2.7.0 changes the message for exit code 11 (not sufficient free memory). The server continues to give `503 insufficient_memory` and adds the message of vois-cli. A new test makes sure that this occurs for the two messages.
- With `speed`, Expressive, Multilingual, Omni and Craft keep the pitch of the voice in Vois Studio 2.7.0. For these engines and a speed that is not 1.0, Vois Studio does not use audio that a previous version keeps. It generates the audio again. Sonic, the default engine of the server, does not change.

## 0.1.3 (2026-12-05)

- Agrees with Vois Studio 2.6.5. See the [Vois Studio changelog](https://vois.so/changelog?utm_source=github&utm_medium=speech-endpoint&utm_campaign=oss). For the server, these did not change: the flags of `tts generate` and `voice list`, the WAV output, the exit codes and the voice IDs. The new output folder errors of vois-cli 2.6.5 do not apply, because the server gets the audio from `--output -`.
- When Vois Studio cannot examine a paid plan online (`data.reason: "plan_unconfirmed"`, exit code 7), the server gives `503 plan_unconfirmed` and tells the user to connect to the internet. This applies to `POST /v1/audio/speech` and `GET /v1/audio/voices`. The answer has no `Retry-After`. Before, the server gave `402 plan_required` with a link to the pricing page, also to a user who has a paid plan.

## 0.1.2

- Agrees with Vois Studio 2.6.4. These did not change: `tts generate`, `voice list`, the WAV output, the exit codes, the `data.reason` values, the engine IDs and the Sonic voice IDs.
- When vois-cli reports the number of a sentence that it could not generate cleanly, vois-cli 2.6.4 stops with exit code 1. Then the server gives `500 vois_cli_error` and keeps the vois-cli text in the message. Almost silent audio gives `400 near_silent`, as before.
- On Windows, vois-cli 2.6.4 starts on a computer that does not have the Microsoft Visual C++ runtime.

## 0.1.1

- The live tests with Vois Studio 2.6.3 pass for all six engines.
- When this computer does not have the engine or a Fast language (`data.reason: "package_not_installed"` in Vois Studio 2.6.3 and after), the server gives `400 engine_not_installed`. The message keeps the text from vois-cli, which names the engine or the language. Before, the server gave `500 vois_cli_error`.
- `data.reason: "voice_not_found"` (Vois Studio 2.6.3 and after) gives `404 voice_not_found`, as exit code 4 did before.

## 0.1.0

- `POST /v1/audio/speech` in the OpenAI format, with the formats mp3, opus, aac, flac, wav and pcm.
- `GET /v1/models` and `GET /v1/audio/voices`.
- The six Vois Studio engines as models. OpenAI voice names give Vois Studio voices that sound almost the same.
- A token, a Host check and a listener only on this computer.
