# GPT ↔ GitHub ↔ Blender VPS Bridge

A starter pipeline for generating Blender scenes on your VPS and returning preview images plus GLB/BLEND files as GitHub Actions artifacts.

## Workflow

1. GPT edits scripts in this repository.
2. A push to `main` starts the workflow.
3. A self-hosted GitHub Actions runner on your VPS executes Blender in background mode.
4. Blender saves a PNG preview, a GLB model, and an editable BLEND project.
5. The workflow uploads those files as an artifact. The preview can be inspected and used to guide the next revision.

This is a render-and-review loop, **not a live remote desktop or real-time viewport stream**.

## VPS requirements

- Linux VPS with outbound HTTPS access to GitHub.
- Blender 4.2+ available as `blender` on PATH.
- Git and standard shell utilities.
- A GitHub self-hosted Actions runner registered to this repository.

The first test uses simple meshes and CPU rendering. A GPU is not required, though rendering speed depends on CPU/RAM.

## Register the VPS runner

1. Open this repository on GitHub.
2. Go to **Settings → Actions → Runners → New self-hosted runner → Linux**.
3. Select the VPS architecture and follow the exact commands GitHub displays.
4. Enter the short-lived registration token only in the VPS terminal. Never paste it into chat or commit it.
5. Start the runner with `./run.sh`. For persistent operation, use GitHub's `svc.sh` instructions.

Prefer a dedicated non-root Linux user for the runner. Do not expose its work directory or runner service publicly. Never commit PATs, runner tokens, SSH keys, VPS passwords, or other secrets.

## Trigger the first build

Once the runner is online, a push to `main` starts the workflow. The workflow is intentionally restricted to pushes to this repository's `main` branch; do not add untrusted pull-request triggers to a self-hosted runner.

## Run Blender manually

From the repository root:

```bash
mkdir -p artifacts
blender --background --factory-startup --python scene/generate_tree.py -- --output-dir artifacts
```

## First test output

- `preview.png` — camera preview for visual review.
- `tree.glb` — GLB model to import into Godot.
- `scene.blend` — editable Blender scene.
- `build-info.json` — Blender version and export metadata.

## Limits

GPT can inspect the rendered preview after it is made available in the conversation, then revise the script and trigger another build. The GitHub connector does not itself execute commands on your VPS; the self-hosted runner is the execution link.
