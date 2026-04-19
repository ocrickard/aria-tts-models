# AriaTTS model assets

ONNX runtime assets for [AriaTTS](https://github.com/ocrickard/AriaTTS) inference
in the browser (via `onnxruntime-web`) and on iOS/macOS (via `AriaTTSKit`).

Versioned ONNX graphs and pre-computed voice KV caches are published as
GitHub Release assets. Hosting them as release assets keeps them off the main
repo history and gives us free, unlimited-bandwidth CDN distribution.

## Layout per release

```
v0.1.0/
├── config.json
├── vocab.json
├── voices.json
├── text_encoder.onnx
├── flow_lm_step.onnx
├── mimi_decode.onnx
└── voices/
    └── <voice_id>_kv_layer{0..5}.npy   (40 emotional voices × 6 layers)
```

## Voices included

8 speakers × 5 emotions (neutral, calm, happy, angry, sad):

| | Female | Male |
|---|---|---|
| | Alice, Emma, Grace, Maya | Samuel, Carter, Davis, Frank |

Synthesized at runtime from the `aria:<speaker>_<emotion>` voice selector.
