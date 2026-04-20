# IHC Color Separation

Immunohistochemical (IHC) staining color separation using **Haematoxylin-Eosin-DAB (HED)** color deconvolution, followed by nuclei segmentation via **Voronoi-Otsu labeling** on GPU.

## Description

This project separates individual stains (Hematoxylin, Eosin, DAB) from IHC-stained histopathology images using the color deconvolution method proposed by Ruifrok & Johnston (2001). The DAB channel is then segmented using `pyclesperanto_prototype` for nuclei detection and analysis.

### Key Steps
1. **RGB → HED conversion** using `skimage.color.rgb2hed`
2. **Stain separation** into Hematoxylin (H), Eosin (E), and DAB (D) channels
3. **Nuclei segmentation** on the DAB channel using Voronoi-Otsu labeling (GPU-accelerated)
4. **Statistical analysis** of segmented nuclei

## Input / Output Images

### Input Image (Ki67 IHC-stained)
![Input Image](Ki67.jpg)

### Output — Hematoxylin Channel
![Hematoxylin](images/H_img.jpg)

### Output — DAB Channel
![DAB](images/DAB_img.jpg)

## Installation

```bash
pip install scikit-image numpy matplotlib pandas pyclesperanto_prototype
```

## Usage

Run the notebook `IHC_Sepration.ipynb` in Google Colab or Jupyter.

## References

- A. C. Ruifrok and D. A. Johnston, *"Quantification of histochemical staining by color deconvolution,"* Analytical and Quantitative Cytology and Histology, vol. 23, no. 4, pp. 291–299, 2001.
- [scikit-image IHC color separation example](https://scikit-image.org/docs/dev/auto_examples/color_exposure/plot_ihc_color_separation.html)
- [pyclesperanto_prototype](https://github.com/clEsperanto/pyclesperanto_prototype)

## Dataset Sources

- [Zenodo WSI Dataset](https://zenodo.org/record/1485967)
- [PESO Dataset](https://www.wouterbulten.nl/blog/tech/peso-dataset-whole-slide-image-prosate-cancer/)

## Author

GitHub: [https://github.com/behnoudshafizadeh/IHC_Color-Sepration](https://github.com/behnoudshafizadeh/IHC_Color-Sepration)
