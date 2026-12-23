# DeepSeek-V4.1-Flash-1214 using Strata

Run DeepSeek-V4.1-Flash-1214 on a 24 GB GPU from a Jupyter notebook, using [Strata](https://github.com/Niko1221/Strata).

## Requirements

- Linux with a GPU that has 24 GB of VRAM (Strata needs 12 GB or more)
- 128 GB of RAM or more for the default model
- 270 GB of free disk space
- Jupyter Notebook

## Usage

Open the notebook and run the cells in order.

1. Install Strata
2. Choose a model, download it and start the server
3. Set up chat
4. Ask a question
5. Draw an SVG
6. Stop the server

> **Note:** There is currently a temporary fix cell between step 1 and step 2 to work around `unknown option --prompt-cache-spread` in Strata `0.1.92` (`strata-dsv41` `0.1.91`). Remove it once Strata fixes the bug upstream.

## Models

The default is `GSQ-RCO-IQ2_XXS`. To change it, edit the `MODEL` line in step 2.

| Model | Best for | RAM | Model size | Free disk |
|---|---|---|---|---|
| `GSQ-RCO-IQ1_S` | Speed | 96-128 GB | 97 GiB | 250 GB |
| `GSQ-RCO-IQ1_M` | Better quality | 128 GB | 113 GiB | 260 GB |
| `GSQ-RCO-IQ2_XXS` | Best quality | 128-192 GB | 129 GiB | 270 GB |

## API

Once started, the server has an OpenAI-compatible API at `http://127.0.0.1:8080/v1`.

## Stop the server

```bash
~/.local/bin/strata launch --stop
```

## Credits

- [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) by DeepSeek
- [GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) by ISTA-DASLab
- [Strata](https://github.com/Niko1221/Strata) by Niko1221