# Generative Media Spec (GMS)

An open HTTP API for serving image, video, and audio generation models. Any GMS client works with any GMS server, and a model exposes the same interface everywhere it is hosted.

**Status: draft `gms/0.1`.** The full specification is [`index.html`](index.html), the reasoning behind it is [`design.html`](design.html), and the machine-readable API definition is [`openapi.yaml`](openapi.yaml).

Everything follows one loop: discover what a model can do, generate, follow along while it runs, and read the results.

## 1. Discover what a model can do

Every model is described by a **manifest**, a machine-readable description of its tasks, inputs, parameters, and presets. The manifest travels with the model, so the same model reads the same on every server:

```
GET /v1/models/black-forest-labs/flux.2
```

```json
{
  "spec": "gms/0.1",
  "source": "hf:black-forest-labs/FLUX.2/gms.json",
  "hash": "sha256:…",
  "manifest": {
    "id": "black-forest-labs/flux.2",
    "modalities": { "in": ["image"], "out": ["image"] },
    "tasks": {
      "text_to_image": {
        "inputs":  { "prompt": { "type": "text", "required": true } },
        "outputs": { "image": { "type": "image" } },
        "parameters": {
          "width":  { "type": "integer", "default": 1024, "min": 256, "max": 2048, "multiple_of": 16 },
          "height": { "type": "integer", "default": 1024, "min": 256, "max": 2048, "multiple_of": 16 },
          "steps":  { "type": "integer", "default": 50, "min": 1, "max": 100 },
          "embedded_guidance_scale": { "type": "number", "default": 4.0, "min": 1.0, "max": 10.0 },
          "seed": { "type": "integer" },
          "num_outputs": { "type": "integer", "default": 1, "min": 1, "max": 4 },
          "caption_upsample_temperature": { "type": "number", "min": 0, "max": 1, "default": 0.15 }
        }
      },
      "image_to_image": {
        "inputs": {
          "prompt": { "type": "text", "required": true },
          "image": { "type": "image", "required": true, "multiple": { "max": 10 } }
        },
        "outputs": { "image": { "type": "image" } },
        "parameters": { "…": "same as text_to_image" }
      }
    },
    "adapters": { "lora": { "targets": ["transformer"] } }
  },
  "server": {
    "tasks": { "text_to_image": {}, "image_to_image": {} },
    "capabilities": ["sse", "previews", "wait", "adapters"],
    "adapters": { "max": 4, "sources": ["hf", "https"] }
  }
}
```

Each task declares its parameters in one flat, typed map: core-vocabulary names like `steps`, `seed`, and `cfg_scale` carry the same meaning in every manifest, and everything else is model-specific. A name is core only when its definition can't be argued with: a quantity (pixels, seconds, megapixels) or a pinned formula (`cfg_scale` is `u + s · (c − u)`, 1 is off). Using one is opt-in per model. From this response, a client can render a complete interface and validate requests before sending them. A server that doesn't handle image inputs hosts `text_to_image` alone and lists only that under `server.tasks`.

## 2. Generate

One request creates one **generation**. The minimal request is a model and its inputs; everything else has defaults, and the server infers the task:

```json
POST /v1/generations
{
  "model": "black-forest-labs/flux.2",
  "inputs": { "prompt": "a lighthouse at dusk, long exposure" }
}
```

Name the task, add media inputs, parameters, a preset, and adapters to the same request shape as you need them:

```json
{
  "model": "black-forest-labs/flux.2",
  "task": "image_to_image",
  "inputs": {
    "prompt": "a lighthouse at dusk, long exposure",
    "image": [ { "type": "image", "url": "https://…/style.png" } ]
  },
  "parameters": { "width": 1536, "height": 1024, "seed": 42 },
  "output_format": "image/png",
  "response_format": "url",
  "adapters": [ { "type": "lora", "path": "hf:someone/lighthouse-lora", "scale": 0.8 } ]
}
```

Validation is strict: a parameter the model doesn't declare is rejected with a pointer to the offending field, never silently ignored.

```json
400 Bad Request
{ "error": { "code": "invalid_request", "message": "width must be a multiple of 16, got 700", "pointer": "/parameters/width" } }
```

## 3. Follow along

A generation starts as `queued`, moves to `generating`, and completes on its own (or ends `canceled`). Poll it, or subscribe to its event stream:

```
GET /v1/generations/gen_31ab/events?previews=true

event: progress   → {step, total_steps, fraction} for progress bars
event: preview    → disposable in-progress frames (opt-in)
event: complete   → the finished generation
event: error      → the generation failed
```

On models that decode incrementally, `…/outputs/video/stream` is a growing file that any `<video>` element can play while the model is still generating.

## 4. Read the results

The completed generation carries its named outputs, the seed used, and the model revision that ran. The seed alone does not promise the same output on a rerun; a server that has verified bit-identical reruns advertises the `reproducible` capability. Each artifact reports its delivered properties, so a value the server snapped to the model's grid is visible in the output itself:

```json
{
  "id": "gen_31ab",
  "model": "black-forest-labs/flux.2",
  "revision": "a1b2c3d4",
  "status": "complete",
  "created_at": "2026-09-19T12:00:00Z",
  "progress": null,
  "outputs": { "image": [ { "url": "…/out.png", "media_type": "image/png", "width": 1536, "height": 1024 } ] },
  "expires_at": "2026-09-19T13:00:00Z",
  "seed": 42,
  "usage": { "compute_seconds": 3.2 }
}
```

A generation that fails returns the same error envelope when polled, with the HTTP status that fits the cause (for example `500 internal` for an out-of-memory error).

## Repository contents

| File | Description |
| --- | --- |
| `index.html` | The specification, with an end-to-end LTX 2.5 example and the API reference. Self-contained single file. |
| `design.html` | The reasoning behind each mechanism, including the decisions from the first review round. |
| `openapi.yaml` | OpenAPI 3.1 definition of the HTTP surface. |
| `schemas/manifest.schema.json` | JSON Schema for the `gms.json` manifest document. |
| `manifests/` | Example manifests: FLUX.2, LTX 2.5, ACE-Step 1.5. |
