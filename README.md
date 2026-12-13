# WhatsApp PC Bridge

Control your PC from a WhatsApp Agent chat: shell commands, a local LLM agent (Unsloth Studio) and image generation (ComfyUI).

Only one mode is active at a time. The default is command mode.

## Setup

```
pip install requests python-dotenv pypdf
python server.py
```

Create `.env` next to `server.py`:

```
WA_API_KEY=your-whatsapp-agent-key
ALLOWED=user:your-id

UNSLOTH_URL=http://127.0.0.1:8001
UNSLOTH_API_KEY=sk-unsloth-your-key
UNSLOTH_USER=unsloth
UNSLOTH_PASSWORD=your-studio-password
UNSLOTH_START_CMD=unsloth studio -p 8001
PYTHONUTF8=1

COMFY_URL=http://127.0.0.1:8188
COMFY_START_CMD='"D:\UsefulData\AI\ComfyUI_windows_portable\python_embeded\python.exe" -s "D:\UsefulData\AI\ComfyUI_windows_portable\ComfyUI\main.py" --windows-standalone-build --port 8188'

CONFIRM_AGENT_ACTIONS=1
```

- Leave a `*_START_CMD` empty if you start that app yourself.
- Never commit `.env`.

## Models

**Unsloth:** the list is what Studio's model picker finds: Hugging Face cache, custom folders, LM Studio and Ollama. If a GGUF is missing, add its folder as a custom folder in Studio, then send `Load Unsloth` again.

**ComfyUI:** checkpoints come from `ComfyUI\models\checkpoints`, pose ControlNets from `ComfyUI\models\controlnet`. Models in `diffusion_models` (e.g. Flux) are not supported.

## Commands

### Any mode

| Command | Action |
|---|---|
| `help` | Command list |
| `status` | Mode, loaded model, current folder |
| `!<command>` | Run a shell command |
| `get <path>` | Send a file to WhatsApp |

### Command mode (default)

Any other text runs in PowerShell (the system shell on Linux/macOS). `cd` is remembered. Photos and files you send are saved to `wa_bridge/inbox` in your user folder.

### Unsloth

| Command | Action |
|---|---|
| `Load Unsloth` | All models, numbered |
| `List Unsloth Models` | Only Unsloth-named models |
| `Load Unsloth 3` | Load by number |
| `Load Unsloth 3:Q4_K_M` | Load a specific GGUF quant |
| `Load Unsloth <name>` | Load by name or part of it |
| `reset` | Clear chat history |
| `unload unsloth` | Unload, back to command mode |

After loading, your texts go to the model. It can list, search, read, write and send files and run commands (needs a model with tool calling). Before writing or running it asks `yes / no`.

### ComfyUI

| Command | Action |
|---|---|
| `Load ComfyUI` | Image mode, shows settings and models |
| `List ComfyUI Models` | Numbered checkpoints and ControlNets |
| `ComfyUI set model 1` | Pick a checkpoint |
| `ComfyUI set controlnet 1` | Pick a pose ControlNet |
| `ComfyUI set cfg 7 and steps 25` | Change settings |
| `ComfyUI settings` | Current values |
| `unload comfyui` | Unload, back to command mode |

Settings: `model`, `controlnet`, `cfg`, `steps`, `resolution`, `width`, `height`, `sampler` (or `decoding_method`), `scheduler`, `denoise`, `seed` (-1 = random), `batch`, `strength`.

| Type | Send |
|---|---|
| Text to image | `A mountain at sunset` |
| With options | `positive_prompt: A mountain, negative_prompt: blurry, cfg: 7, resolution: 768x768` |
| Image to image | Photo with caption `oil painting style, denoise: 0.6` |
| Pose | Photo with caption `an astronaut, pose:yes` |

Options inside a prompt apply to that image only. Pose needs a ControlNet of the same family as the checkpoint (SD 1.5 or SDXL). `comfyui_controlnet_aux` extracts the skeleton from a normal photo; without it, send a skeleton image.

## Test order

1. `help`, `status`, `hostname`, `dir`
2. `echo hello > test.txt`, then `get test.txt`
3. `Load Unsloth`, `Load Unsloth 1`, `hey`
4. `Create hello.txt with the text hi`, reply `yes`
5. `unload unsloth`
6. `Load ComfyUI`, `ComfyUI set model 1`, `A mountain at sunset`
7. Photo with a caption (image to image), then pose
8. `unload comfyui`, `status`

## Troubleshooting

| Problem | Check |
|---|---|
| No reply, console says `Ignored sender` | `ALLOWED` matches the printed ID |
| `401` from Unsloth | Studio username and password in `.env` |
| `409` on load | Restart Unsloth Studio |
| `not reachable` | App is running on that port; see `wa_bridge/services.log` |
| Model missing from list | Add its folder in Studio |
| HTTP 409 from WhatsApp | Another copy of `server.py` is running |

## Safety

The bridge has the same access as your Windows account. Keep `CONFIRM_AGENT_ACTIONS=1`, keep your keys private, and don't send secrets through the chat.
