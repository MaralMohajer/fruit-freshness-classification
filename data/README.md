# FRUIT-16K dataset

This project uses the **Spoiled and Fresh Fruit Inspection Dataset**, also known as FRUIT-16K.

## Source and attribution

Pachon Suescun, Cesar Giovany; Pinzón Arenas, Javier Orlando; Jiménez-Moreno, Robinson (2020), “Spoiled and fresh fruit inspection dataset”, Mendeley Data, V1.

- Dataset page: https://data.mendeley.com/datasets/6ps7gtp2wg/1
- DOI: https://doi.org/10.17632/6ps7gtp2wg.1
- License: [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)

## Composition

The dataset contains 16,000 images across eight fruit types:

```text
Banana, Lemon, Lulo, Mango, Orange, Strawberry, Tamarillo, Tomato
```

Each fruit type contains 1,000 fresh and 1,000 spoiled images. Folder names beginning with `F_` represent fresh samples; folders beginning with `S_` represent spoiled samples.

## Local archive

The notebook checks for:

```text
data/FRUIT-16K.zip
```

The provided local archive is 106,553,139 bytes, which exceeds GitHub's 100 MB per-file limit. It is therefore excluded by `.gitignore` and is not committed to the repository. When the archive is unavailable locally, the notebook downloads it from the official Mendeley Data storage URL.

The ZIP also contains a `__MACOSX` directory with 16,000 metadata entries. These are not images and are skipped during extraction. The actual `FRUIT-16K` directory contains 16,000 JPEG images.

Local archive SHA-256:

```text
E4CE4F837095FF95E557DF53649422750B00D8A3A50D3C4055662203D716F108
```
