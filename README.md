# Generative Media Spec (GMS)

An open HTTP API for serving image, video, and audio generation models. Any GMS client works with any GMS server, and a model exposes the same interface everywhere it is hosted.

**Status: draft `gms/0.1` — internal.** The full specification is [`index.html`](index.html); the machine-readable API definition is [`openapi.yaml`](openapi.yaml).

Everything follows one loop: discover what a model can do, generate, follow along while it runs, and build on the results.

## 1. Discover what a model can do

Every model is described by a **manifest**, a machine-readable description of its operations, inputs, parameters, and presets. The manifest travels with the model, so the same model reads the same on every server:

```
GET /v1/models/black-forest-labs/flux.2
```

```json
{
  "spec": "gms/0.1",
  "canonical": { "source": "hf:black-forest-labs/FLUX.2/gms.json", "hash": "sha256:…" },
  "manifest": {
    "id": "black-forest-labs/flux.2",
    "modalities": { "out": ["image"] },
    "operations": {
      "text_to_image": {
        "inputs":  { "prompt": { "type": "prompt", "required": true } },
        "outputs": { "image": { "type": "image" } },
        "params": {
          "core": {
            "width":  { "default": 1024, "multiple_of": 16, "min": 256, "max": 2048 },
            "height": { "default": 1024, "multiple_of": 16, "min": 256, "max": 2048 },
            "steps":  { "default": 50, "min": 1, "max": 100 },
            "guidance_scale": { "kind": "distilled", "default": 4.0 },
            "seed": {},
            "count": { "default": 1, "max": 4 }
          },
          "custom": {
            "caption_upsample_temperature": { "type": "number", "minimum": 0, "maximum": 1 }
          }
        },
        "presets": {
          "default": {},
          "fast": { "params": { "steps": 28 } },
          "quality": { "params": { "steps": 50 } }
        }
      },
      "image_to_image": {
        "inputs": {
          "prompt": { "type": "prompt", "required": true },
          "image": { "type": "image", "required": true, "multiple": { "max": 10 } }
        },
        "outputs": { "image": { "type": "image" } }
      }
    },
    "adapters": { "lora": { "targets": ["transformer"] } }
  },
  "server": {
    "operations": ["text_to_image", "image_to_image"],
    "capabilities": ["sse_progress", "previews", "wait", "adapters"],
    "adapters": { "max": 4, "sources": ["hf", "https"] }
  }
}
```

From this response, a client can render a complete interface and validate requests before sending them. A server that doesn't handle image inputs hosts `text_to_image` alone and lists only that under `server.operations`.

## 2. Generate

One request creates one **generation**. The minimal request is a model, an operation, and a prompt; everything else has defaults:

```json
POST /v1/generations
{
  "model": "black-forest-labs/flux.2",
  "operation": "text_to_image",
  "inputs": { "prompt": "a lighthouse at dusk, long exposure" }
}
```

Add media inputs, parameters, and LoRAs to the same request shape as you need them:

```json
{
  "model": "black-forest-labs/flux.2",
  "operation": "image_to_image",
  "preset": "fast",
  "inputs": {
    "prompt": "a lighthouse at dusk, long exposure",
    "image": [ { "url": "https://…/style.png" } ]
  },
  "params": { "width": 1536, "height": 1024, "seed": 42 },
  "adapters": [ { "ref": "hf:someone/lighthouse-lora", "scale": 0.8 } ]
}
```

Validation is strict: a parameter the model doesn't accept is rejected with a pointer to the offending field, never silently ignored.

## 3. Follow along

A generation starts as `queued`, moves to `generating`, and completes on its own. Poll it, or subscribe to its event stream:

```
GET /v1/generations/gen_31ab/events

event: progress   → stage and step numbers for progress bars
event: preview    → disposable in-progress frames
event: complete   → the finished generation
```

On models that decode incrementally, `…/outputs/video/stream` is a growing file that any `<video>` element can play while the model is still generating.

## 4. Read the results

The completed generation carries its named outputs plus a `resolved` block reporting what actually ran: the seeds used, values the server snapped or chose, effective parameters, and the exact model version. Any generation can be reproduced from it:

```json
{
  "status": "complete",
  "outputs":  { "image": [ { "url": "…/out.png", "width": 1536, "height": 1024 } ] },
  "resolved": {
    "params": { "steps": 28, "…": "…" },
    "samples": [ { "seed": 42 } ],
    "model_version": "sha256:…"
  }
}
```

## 5. Build on previous generations

Any media input can reference an earlier generation's output instead of re-uploading it, optionally selecting a window in time or space. This covers retakes, repainting a section, extending a track, remixing a video, and chaining clips:

```json
{
  "operation": "repaint",
  "inputs": {
    "source": { "generation": "gen_9f2c", "output": "audio",
                "window": { "start": 43.0, "end": 58.0 } },
    "caption": "drop the drums, keep the pad"
  }
}
```

## Repository contents

| File | Description |
| --- | --- |
| `index.html` | The specification, with an end-to-end LTX 2.5 example and the API reference. Self-contained single file. |
| `design.html` | The reasoning behind each mechanism. |
| `openapi.yaml` | OpenAPI 3.1 definition of the HTTP surface. |
| `schemas/manifest.schema.json` | JSON Schema for the `gms.json` manifest document. |
| `manifests/` | Example manifests: FLUX.2, LTX 2.5, ACE-Step 1.5. |
