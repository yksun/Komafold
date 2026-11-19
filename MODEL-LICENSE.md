# MangaColorizer.mlmodelc — licence and attribution

- Original work: **Manga Light Colorizer V6** (generator weights) by **sharky172**,
  https://huggingface.co/sharky172/manga-light-colorizer
- Licence: **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**,
  https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode
- Changes: converted from ONNX to Core ML (FP32 compute, 8-bit palettised weights) and compiled to
  `.mlmodelc`. The network and the learned weights are otherwise unchanged.
- This adaptation is shared under the same licence, CC BY-NC-SA 4.0. No warranty.
- The files are offered here, outside the App Store, so that no additional terms or technical measures
  restrict them. The Komafold app is free and downloads them only when a user turns AI colourise on.

Files (release `colour-model-1`), each placed at the given path inside `MangaColorizer.mlmodelc`:

| Asset | Path | Bytes |
|---|---|---|
| MangaColorizer-coremldata.bin | coremldata.bin | 461 |
| MangaColorizer-metadata.json | metadata.json | 2417 |
| MangaColorizer-model.mil | model.mil | 750680 |
| MangaColorizer-weight.bin | weights/weight.bin | 46825152 |
| MangaColorizer-analytics-coremldata.bin | analytics/coremldata.bin | 243 |
