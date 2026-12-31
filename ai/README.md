# AI files for Clip editor

The app downloads these only when you ask for the player cutout or your own voice. They run on your own device.

- `ort.wasm`: ONNX Runtime Web, MIT, Microsoft
- `cut.onnx`: Silueta, from U-2-Net, Apache 2.0, Xuebin Qin and others, by way of rembg (MIT). Weights stored in half precision.
- `enc`, `lm`, `lm_flow`, `decoder`, `tc`, `vocab`, `token_scores`: Pocket TTS by Kyutai, CC BY 4.0, ONNX files by KevinAHM and the sherpa-onnx project. Changed here: the voice encoder reads the whole recording instead of the first second, some weights are stored in half precision, and the memory is 640 steps long.

Only copy your own voice, or a voice whose owner said yes.
