# Changelog

## 0.3.29

- Bump bundled modelship to 0.17.0.


## 0.3.28

- Bump bundled modelship to 0.16.0.


## 0.3.27

- Bump bundled modelship to 0.15.0.


## 0.3.26

- New `extra_loaders` option: set it to `vllm` to run `vllm` models. Since modelship 0.14.0 the image no longer carries vLLM; the first start installs it into the add-on's data folder (about 3 GB), later starts reuse it.

## 0.3.25

- Bump bundled modelship to 0.14.0.


## 0.3.24

- Bump bundled modelship to 0.13.0.


## 0.3.23

- Read secrets (`{secret: name}` in a `models.yaml`) from `secrets.yaml` in the add-on config folder (needs modelship 0.13.0).

## 0.3.22

- Bump bundled modelship to 0.12.2.


## 0.3.21

- Bump bundled modelship to 0.12.1.


## 0.3.20

- Bump bundled modelship to 0.12.0.


## 0.3.19

- Bump bundled modelship to 0.11.0.


## 0.3.18

- Bump bundled modelship to 0.10.0.


## 0.3.17

- Bump bundled modelship to 0.9.1.


## 0.3.16

- Docs: remove the last mentions of the retired Modelship Conversation integration from the changelog.

## 0.3.15

- Docs: connect any OpenAI-compatible integration to `http://<add-on-host>:8000/modelship/v1`.

## 0.3.14

- Launch with `mship start`: modelship 0.8+ no longer ships `mship_deploy.py` or `/.venv`, so 0.3.13 did not start.
- API base URL is `http://<add-on-host>:8000/modelship/v1` (modelship 0.7.13+ mounts the gateway under its name).
- Move an existing `hf/` cache to `huggingface/` under `cache_dir`.
- `state_store` takes `memory://` or `redis://` only (modelship removed `file://` in 0.7.0); new `redis_password` option, since modelship rejects a password in the URI.
- Home Assistant watches `/modelship/health` and restarts the add-on if the gateway stops answering.
- Docs: model choice for the CPU image and the API base URL.

## 0.3.13

- Bump bundled modelship to 0.9.0.


## 0.3.12

- Bump bundled modelship to 0.7.15.


## 0.3.11

- Bump bundled modelship to 0.7.14.


## 0.3.10

- Bump bundled modelship to 0.7.12.


## 0.3.9

- Bump bundled modelship to 0.7.8.


## 0.3.8

- Bump bundled modelship to 0.7.7.


## 0.3.7

- Bump bundled modelship to 0.7.5.


## 0.3.6

- Bump bundled modelship to 0.7.1.


## 0.3.5

- Bump bundled modelship to 0.6.5.


## 0.3.4

- Bump bundled modelship to 0.6.4.


## 0.3.3

- Bump bundled modelship to 0.6.3.


## 0.3.2

- Bump bundled modelship to 0.6.2.


## 0.3.1

- Bump bundled modelship to 0.6.1.


## 0.3.0

- **Removed profile support**: the `profile` option is gone, along with the
  auto-generated `models_stack_<profile>.yaml`. Future modelship versions drop
  profile generation, so this feature would stop working regardless — set
  `config_file` to your own `models.yaml` instead (now the only way to configure
  models, and required). The add-on refuses to start without it.
- **`log_level` moved under "show optional configuration options"**: it now
  defaults to `info` like before, just no longer forced into the always-visible
  section. `config_file`, `state_store` and `cache_dir` already lived there.
- Bump bundled modelship to 0.6.0.

## 0.2.4

- **`memory://` is now the default `state_store`**: with the reconcile-on-every-start
  behaviour, modelship rebuilds the cluster from the config on boot, so a durable state
  store no longer earns its keep. Set `state_store: file://` (or `redis://…`) to keep
  the old persistent behaviour.

## 0.2.3

- Bump bundled modelship to 0.5.7.


## 0.2.2

- Bump bundled modelship to 0.5.6.

## 0.2.1

- **Reconcile on every start**: the running models are made to match the selected
  profile / `models.yaml` exactly (editing the config or switching profile removes or
  replaces stale deployments, instead of additively piling them up — which the new
  durable state store would otherwise persist across restarts).

## 0.2.0

- **Renamed the add-on to "Modelship"** (slug `modelship`). It now runs a vanilla
  modelship server instead of bundling a Wyoming bridge, so the Wyoming protocol
  (port `10300`) is gone; clients use the OpenAI API.
- **Profile selection**: choose `chat`, `assistant`, `studio` or `everything` instead
  of a fixed stack.
- **Custom config**: point the server at your own `models.yaml` via `config_file`
  (overrides the profile). Generated profile configs and custom configs both live in
  the add-on config folder, where you can inspect and edit them.
- **State store**: configurable via `state_store` (`file://`, `memory://`, `redis://…`);
  durable by default.
- **Relocated the cache** to `/share/modelship` (configurable via `cache_dir`) so model
  weights are reachable from the Samba/File-editor add-ons and can be cleared.
- Existing "Modelship Voice" installs are a separate add-on; reinstall under the new
  name (the old model cache on `/data` is not migrated).

## 0.1.8

- Bump bundled modelship to 0.5.5.


## 0.1.7

- Fix the Wyoming bridge crashing on startup with `Unknown level: 'TRACE'`
  when the add-on's log level is set to `trace`. modelship defines a custom
  TRACE level (below DEBUG); the bridge now registers it and falls back to
  DEBUG for any unrecognized level name instead of crashing.
- Don't take the container down when modelship serves no STT/TTS model. A
  generate-only stack still exposes the OpenAI API on `:8000`; the bridge now
  logs a warning and idles instead of exiting (which restarted the whole add-on).
- Remove the `model_stack` option. The add-on ships a single `assistant`
  profile (chat + STT + TTS); the `everything` choice is gone.
- Quiet the startup readiness polling. The bridge's "waiting for modelship"
  line and httpx's per-request logs (the `/readyz` poll) now only show at the
  `debug`/`trace` log level instead of spamming `info`.


## 0.1.6

- Bump bundled modelship to 0.5.3.


## 0.1.5

- Bump bundled modelship to 0.5.2.


## 0.1.4

- Bump bundled modelship to 0.5.1.

## 0.1.3

- Fix usecase discovery: read modelship's generated
  `config/models_stack_<profile>.yaml` (a profile doesn't produce `models.yaml`),
  with a fallback to the newest generated stack file.

## 0.1.2

- Fix the Wyoming bridge failing to start (`No module named bridge`) by putting
  the bridge package on `PYTHONPATH` in the supervisor.

## 0.1.1

- Bump bundled modelship to 0.5.0.


## 0.1.0

- Initial release.
- Bundles modelship (CPU `assistant` profile) with a Wyoming bridge exposing
  speech-to-text (whisper) and text-to-speech (Kokoro) to Home Assistant Assist.
- Auto-discovers the STT/TTS model names from the bundled `models.yaml`.
- Exposes modelship's OpenAI API on port 8000 for the conversation LLM.
- Supports `amd64` and `aarch64`.
