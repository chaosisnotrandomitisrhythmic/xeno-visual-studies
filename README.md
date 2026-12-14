# xeno-visual-studies

Code from [XenoVisual Studies](https://www.xenovisualstudies.com) (XVS), a network for artistic
experiment and critical thinking about the new visualities that emerge from AI image models,
started in 2022 at Medialab Matadero, Madrid.

## What is here

`Clip Embeddings.ipynb` asks where a "xenoimage" lands when a vision model looks at it. It takes
the Xeno Trucha image set (9,469 photographs from Imagenette, ten ImageNet classes, with 67
xenoimages planted among them), computes CLIP ViT-B/32 embeddings, reduces them with t-SNE and
plots the result as an interactive Plotly scatter coloured by label.

The same image set can be browsed as a map in the
[Xeno Trucha demo](https://chaosisnotrandomitisrhythmic.github.io/xeno-demos/xeno-trucha/)
(source: [xeno-demos](https://github.com/chaosisnotrandomitisrhythmic/xeno-demos)).

The images are not in this repository. Set `IMAGES_PATH` in the notebook to a folder with one
subfolder per label.

## Related

- Esther Rizo-Casado, "Camilla_Horde: A Thermo-Artistic Device for Hauntological Computing",
  *Leonardo* 59(4), 2026. [doi:10.1162/leon.a.2711](https://doi.org/10.1162/leon.a.2711)
- [XenoVisual Studies at Medialab Matadero](https://www.medialab-matadero.es/proyectos/xenovisual-studies-xvs)

## License

Apache 2.0, see `LICENSE`.

## Installation

```bash
conda env create -f environment.yml
conda activate tsne
```

## Run notebook

```bash
jupyter notebook
```
