# Pat for Codex and Czech

This fork uses the installed Codex CLI through its documented app server protocol and the existing ChatGPT login. Claude Code and an Anthropic account are not required. No API keys or login tokens are copied into this project.

The version tested here is Codex CLI 0.153.4 on Windows x64. The inherited configured model was `gpt-6.1-sol`. Set `PAT_CODEX_MODEL` to choose another model available to your account. Set `VOICE_LOOP_CODEX` to the absolute native `codex.exe` path if automatic discovery fails. A `.cmd` or `.ps1` wrapper is not accepted for that override.

## Czech

Use `language: "cs"` in `place_call`, or choose Čeština in the note's incoming call menu. English remains the API default for compatibility. The note's Codex dispatcher selects Czech for Czech requests unless another language is requested.

Czech recognition uses the quantized ONNX Parakeet TDT v3 model. Speech uses Piper `cs_CZ-jirka-medium`. Call openings, identity questions, time limit messages, handoff messages, speech prompts, name controls and stored relative date handling include Czech. Every call still discloses that the speaker is an AI.

The Czech model revisions and hashes are recorded in `voice-loop/czech_assets.py`. Only verified ONNX and text/configuration data are loaded. Recognition does not execute model repository Python code. Models occupy about 700 MB in addition to the software dependencies.

## Installation

Keep the project folder in a stable location. Install Python 3.12 and Codex CLI, then sign in with `codex login` if needed.

```powershell
powershell -File .\setup-codex.ps1
```

This installs the hash pinned Python wheels, downloads verified Czech models and registers `pat-phone` with Codex. It does not change audio drivers, Bluetooth pairing, Phone Link or startup settings, and does not place a call. Existing Codex chats may require an MCP restart before they see the registration.

The current local task installation already has the dependencies and Czech models. Its MCP transport has been checked using the actual SDK and the read only `list_contacts` tool. The name and terms gate remains intact. No user profile or acceptance was invented.

For the optional full phone setup:

```powershell
powershell -File .\setup-codex.ps1 -ConfigurePhone
```

That runs the adapted upstream phone installer. It can install VB CABLE and Voicemeeter drivers, enable Developer Mode, register the Windows phone helper, disable Phone Link startup and require a reboot. Those optional driver installer payloads were not downloaded or scanned during this adaptation. The full phone installer was syntax checked but not executed. Review and scan its actual payloads before deployment.

An iPhone or Android phone must be paired through Bluetooth and support the Windows hands free calling path. Normal mobile plan charges apply. Open `note.py` with the project environment to finish the name and terms setup and select the phone. No phone call was made or tested during this work.

## Verification

```powershell
.venv\Scripts\python.exe -m unittest discover
```

The default suite uses fake models and phones. The upstream live rehearsal now requires `PAT_RUN_LIVE_TESTS=1`. GUI tests can use `QT_QPA_PLATFORM=offscreen`. One native device inventory test is skipped if fewer than two render endpoints are available.

Live verification performed without a telephone call included a two turn Czech conversation through Codex, an actual Codex dynamic tool invocation through the Pat MCP transport, and local Czech synthesis followed by recognition with all audio device entry points blocked. Product names were not recognized perfectly, so names, times and order details require readback confirmation. Synthetic audio is not real telephone acceptance evidence.

## Backend boundaries

Voice conversations are ephemeral and have no environment access. Inherited MCP registrations, connected apps, plugins, hooks, memory, shell tools and browsing are disabled for this child Codex client. Permission requests are declined. The note dispatcher enables the Codex local tool host required by CLI 0.153 and allows only `place_call`, `get_call`, `contact_notes` and `list_contacts` as client defined tools. Its threads remain read only. This configuration is not an operating system isolation guarantee for every future Codex version.

Each conversation keeps its context across turns. Cancellation uses `turn/interrupt`. Deadlines and process exit failures are reported. Windows job objects close only the child Codex process tree owned by this client. The main Codex app, other chats, global model settings and the user's foreground input are not controlled by this implementation.

Call content is sent to OpenAI through Codex. Contact files and transcripts remain local, subject to the same phone number masking limits as upstream. Voice and task instructions do not make arbitrary orders or commitments authorized. Calls must match the owner's actual request and budget.

## Provenance

Based on upstream commit `1340f9e9a1cbbb8fba5329a030fa2d74aab21509` of [azizdaurov/pat-phone-agent-tool](https://github.com/azizdaurov/pat-phone-agent-tool). This is a modified fork, not an official Oasis Team or OpenAI product. Original copyright notices and Apache 2.0 license are retained. Speech models retain their own licenses: see the [NVIDIA model card](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) and [Piper Czech model card](https://huggingface.co/rhasspy/piper-voices/blob/e5349433ed883a32f893a434dc43a6c66b95ef7c/cs/cs_CZ/jirka/medium/MODEL_CARD).
