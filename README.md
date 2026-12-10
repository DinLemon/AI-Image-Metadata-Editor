# AI Image Metadata Editor

A single-file, offline HTML tool for viewing and editing the generation data stored inside AI images: prompts, models, LoRAs and settings. Open `index.html` in any modern browser. Nothing to install and nothing gets uploaded.

The interface is available in English and Russian, with light and dark themes.

## Usage

1. Open `index.html` in your browser (Chrome, Edge, Firefox or Safari).
2. Drag an image into the window or click **Choose an image**.
3. Edit the prompt, the negative prompt, the models or the settings.
4. Click **Save image** (or press `Ctrl+S`). The edited image downloads under its original file name.

Use the buttons in the top-right corner to switch the language and the theme. Your choice is remembered.

## Features

- **Reads metadata** from PNG, JPG and WEBP images.
  - Automatic1111 / Forge: full support.
  - ComfyUI, NovelAI and InvokeAI: the prompt and main settings are extracted.
- **Saves metadata** in the Automatic1111 / Forge format, which most tools and websites understand.
- **CivitAI check**: each model, LoRA and embedding is looked up on CivitAI by its hash. The app shows the model name, version and base model, with a direct link to its page. It also warns you when a hash is not found, when a hash looks malformed, or when the type does not match (for example, a LoRA listed as a checkpoint).
- **Generation settings form**: sampler and scheduler (pick from a list or type your own), steps, CFG scale, seed (with a random button), image size and clip skip. Empty fields are not written. Any other setting can be added as a custom key/value pair.
- **Add models and LoRAs by hash**: paste a hash (for example, the AutoV2 hash from a CivitAI model page). If CivitAI knows the hash, the name and type are filled in automatically.
- **Add models and LoRAs** from `.safetensors` files, using a button or drag and drop. The app detects whether the file is a LoRA or a checkpoint and computes its hash locally (AutoV2: 10 characters for checkpoints, 12 for LoRAs). Files larger than 2 GB work too, with no external libraries.
- **ComfyUI workflows**:
  - Choose whether to keep the embedded workflow in the saved image.
  - Download the workflow as a `.json` file you can drag into ComfyUI.
- **Beginner-friendly interface**:
  - Plain-language labels, each setting with a short explanation.
  - An unsaved-changes warning.
  - Works on phones and tablets.

## Privacy

Everything runs locally in your browser. Images and model files never leave your computer. The only network requests are the CivitAI lookups: they send a model's hash (not the file) to the public CivitAI API. Without an internet connection, everything else still works.

## Limitations

- When saving a **JPG**, other EXIF data (camera info, orientation) is replaced by the generation data, the same way Automatic1111 does it.
- JPG metadata is limited to about 64 KB. A large ComfyUI workflow may not fit. In that case, untick **Keep the workflow** and download the workflow separately.
- For ComfyUI, NovelAI and InvokeAI images, only the basic fields are converted. Complex ComfyUI graphs may show only part of the data. The full workflow itself is never lost unless you choose to remove it.
- CivitAI lookups need an internet connection. Offline, the app offers a retry button.
