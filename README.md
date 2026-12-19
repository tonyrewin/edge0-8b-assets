# Tanais Edge0-8B-A1B assets

Pre-converted GGUF assets for the local Edge0-8B-A1B brain of the Tanais app.

Source model: [Edge0/Edge0-8B-A1B-preview](https://huggingface.co/Edge0/Edge0-8B-A1B-preview) (Apache-2.0) by Edge0-AI.
Converted with Edge0's own 8B converter (`convert_mlx_to_gguf.py` / `lora_mlx_to_gguf.py` / `prerouter.py`).

## Release `edge0-8b-v1`

`base.gguf` (5,000,150,112 bytes) is split into three parts under the 2 GiB GitHub release limit:

- `base.gguf.part000` (1,900,000,000 bytes)
- `base.gguf.part001` (1,900,000,000 bytes)
- `base.gguf.part002` (1,200,150,112 bytes)

Concatenate them in order to get `base.gguf`. The remaining files (`lora.gguf`, `prerouter.gguf`, `tokenizer.json`, `chat_template.jinja`, `generation_config.json`, `model.json`, `provenance.json`, `assets.tsv`) are uploaded as-is.
