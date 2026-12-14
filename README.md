# Digital Image Processing from Scratch

> Jupyter notebooks that implement classic **digital image processing** techniques
> **from scratch with NumPy**: histogram equalization, 2-D spatial convolution,
> frequency-domain (Fourier) filtering and mathematical morphology. They are applied to
> medical images (a mammogram and an axial head scan) and to a test image from the
> course textbook.

---

## Academic context

I wrote these notebooks for the course **Introduction to Digital Image Processing**
(*Introdução ao Processamento Digital de Imagens*) during my **BSc in Biomedical
Informatics** at the **Federal University of Health Sciences of Porto Alegre (UFCSPA)**.

The repository holds the code for the course's three graded assessments:

| Assessment | Topic |
|------------|-------|
| **Assignment 1** (*Trabalho Prático 1*) | Histogram equalization and 2-D spatial convolution |
| **Assignment 2** (*Trabalho 2*) | 2-D Fourier transform, frequency-domain filters, and mathematical morphology |
| **Practical exam** (*Prova Prática*) | Morphological filtering followed by edge extraction through convolution |

The course required that the core operations be **written by hand**, with explicit
loops over pixels, instead of calling the ready-made OpenCV functions. OpenCV is used
for image I/O, color conversion, thresholding and building structuring elements, and in
one experiment its built-in erosion and dilation serve as a point of comparison.

The reference textbook is Gonzalez & Woods, *Digital Image Processing*. The notebooks,
comments and docstrings are written in **Portuguese**.

---

## Techniques covered

| Technique | Function(s) | Notebook | Image |
|-----------|-------------|----------|-------|
| Histogram equalization | `equalizacao_histograma` | Assignment 1 | `mamografia.tif` |
| 2-D convolution (mean, median, Laplacian) | `convolucao_2d` | Assignment 1, Exam | `mamografia.tif`, `fig943.tif` |
| 2-D DFT, centered spectrum | `np.fft.fft2`, `np.fft.fftshift` | Assignment 2 | `mri.jpg` |
| Ideal, Gaussian and Butterworth low-/high-pass filters | `idealFilterLP/HP`, `gaussianLP/HP`, `butterworthLP/HP` | Assignment 2 | `mri.jpg`, `STOP.jpg`* |
| Binary erosion | `erosao` | Assignment 2, Exam | `fig943.tif` |
| Binary dilation (with Otsu binarization) | `dilatacao` | Exam | `fig943.tif` |
| Morphological filtering (dilation → erosion) | `dilatacao` + `erosao` | Exam | `fig943.tif` |
| Edge extraction | `convolucao_2d` + Laplacian kernel | Exam | `fig943.tif` |

\* `STOP.jpg` is used only by the development notebook and is not in the repository.

---

## Repository structure

```
processamento-imagens/
├── README.md
├── CodigosPrepI/                 # Final code for Assignment 1 and the exam + input images
│   ├── trabalhoPratico1_Hist-MaicoTriaca-PrepI_Aula.ipynb   # Assignment 1: histogram equalization
│   ├── trabalhoPratico1_Conv-MaicoTriaca-PrepI_Aula.ipynb   # Assignment 1: 2-D convolution
│   ├── ProvaPratica_Prepi-MaicoTriaca.ipynb                 # Practical exam
│   ├── mamografia.tif            # Mammogram
│   ├── fig943.tif                # Gonzalez & Woods, Fig. 9.43
│   └── mri.jpg                   # Axial head scan used as the "MRI" image
├── Trabalho 1/                   # Assignment 1 (development)
│   ├── trabalhoPratico1_Hist-MaicoTriaca-PrepI_Aula.ipynb   # same as in CodigosPrepI/
│   ├── trabalhoPratico1_Conv-MaicoTriaca-PrepI_Aula.ipynb   # same as in CodigosPrepI/
│   └── trabalhoPratico1_Conv-MaicoTriaca-PrepI_Aula-Copy1.ipynb  # scratch: Laplacian on a 4×4 matrix
└── Trabalho 2/                   # Assignment 2 (development)
    ├── Trabalho2_Fouried2D-MaicoTriaca.ipynb        # Fourier transform and frequency filters
    ├── Trabalho2_Morfologia-MaicoTriaca.ipynb       # Morphology: erosion-based filtering
    ├── Trabalho2_Morfologia-MaicoTriaca-Copy1.ipynb # Morphology experiments (erosion + dilation)
    ├── Questao_2.ipynb                              # Google Colab version of the morphology question
    └── fourier_2D-prepi.ipynb                       # Reference notebook: full frequency-filtering pipeline
```

> `CodigosPrepI/` holds the final code for Assignment 1 and the exam (commit *"Códigos
> finais das avaliações"*). `Trabalho 1/` and `Trabalho 2/` hold the development
> notebooks (commit *"Códigos de desenvolvimento"*); Assignment 2 exists only in
> `Trabalho 2/`. The two main Assignment 1 notebooks are **byte-for-byte identical** in
> both places.

### Images

| File | Content | Size |
|------|---------|------|
| `mamografia.tif` | Grayscale mammogram | 482 × 571, 8-bit |
| `fig943.tif` | Fig. 9.43 from Gonzalez & Woods (Ch. 9, *Morphological Image Processing*): dark circles of two sizes on a noisy background | 600 × 600, 8-bit |
| `mri.jpg` | Axial head scan, called the MRI image in Assignment 2 (the file holds PNG data despite its `.jpg` extension) | 504 × 501 |

---

## Assessments

### Assignment 1 — Histogram equalization and spatial convolution (`Trabalho 1/`)

| Notebook | What it does |
|----------|--------------|
| **`trabalhoPratico1_Hist-…ipynb`** | Loads the mammogram with Pillow and equalizes its histogram with `equalizacao_histograma`. The function builds a 256-bin histogram, computes the **cumulative distribution function**, scales it to `[0, 255]` and remaps every pixel with `np.interp`. It plots the original and equalized images with their histograms in a 2×2 grid and saves the figure as `hist_equal.png`. |
| **`trabalhoPratico1_Conv-…ipynb`** | Implements `convolucao_2d(imagem_entrada, filtro, mediana=False)`. The function rotates the kernel by 180° (true convolution, not correlation), adds **zero padding** so the output keeps the input size, then slides the kernel over the image. At each position it takes the element-wise (Hadamard) product and sums it, or, with `mediana=True`, takes the **median** of the neighborhood. It applies three 3×3 kernels to the mammogram: **median**, **mean** (box, 1/9) and **Laplacian** `[[-1,-1,-1],[-1,8,-1],[-1,-1,-1]]`. The comparison is saved as `conv_comparacao.png`. |
| **`trabalhoPratico1_Conv-…-Copy1.ipynb`** | Scratch notebook. Runs the Laplacian and its sign-inverted version on a small 4×4 synthetic matrix (a vertical line plus one bright pixel) to inspect the raw convolution values. |

> The padding is fixed at one pixel, so `convolucao_2d` is meant for **3×3 kernels**.
> The plots use `vmin=0, vmax=255` so that every filtered image is shown on the same
> intensity scale.

### Assignment 2 — Fourier transform and mathematical morphology (`Trabalho 2/`)

**Question 1: frequency domain**

| Notebook | What it does |
|----------|--------------|
| **`Trabalho2_Fouried2D-MaicoTriaca.ipynb`** | Computes the 2-D DFT of the head scan (`np.fft.fft2`), centers it with `np.fft.fftshift` and shows the **log-magnitude spectrum** `log(1 + |F|)`. It reads the coefficient at the center of the shifted spectrum to discuss **F(0,0)**, the DC term related to the average intensity. It then builds and visualizes the transfer functions *H(u,v)* of **ideal** and **Gaussian** low-pass and high-pass filters with cutoffs **D₀ = 40 and 80**. The written conclusion recommends the **Gaussian low-pass with D₀ = 80** for smoothing and the **ideal high-pass** for edge enhancement. |
| **`fourier_2D-prepi.ipynb`** | Reference and development notebook for the full frequency-filtering pipeline: `fft2` → `fftshift` → multiply by *H(u,v)* → `ifftshift` → `ifft2`. It also shows the spectrum and the **phase angle**, and compares **ideal**, **Butterworth** (n = 3, 10, 20) and **Gaussian** low-pass and high-pass filters at D₀ = 10 and 50. It uses a `STOP.jpg` image that is not in the repository. |

**Question 2: morphology** (`fig943.tif`)

| Notebook | What it does |
|----------|--------------|
| **`Trabalho2_Morfologia-MaicoTriaca.ipynb`** | Main solution. It inverts the image so the circles become the white foreground, then applies a hand-written **erosion** (`erosao`) with a 43 × 43 structuring element and inverts the result back. The smaller circles disappear and only the largest ones remain. The written discussion points out the limitation: erosion also **shrinks the circles that are kept**. |
| **`Trabalho2_Morfologia-MaicoTriaca-Copy1.ipynb`** | Experiments that lead to the exam solution. It adds a hand-written `dilatacao` (with Otsu binarization) and a **61 × 61 disk structuring element (radius 30)**, and compares the results with `cv2.erode` and `cv2.dilate`. |
| **`Questao_2.ipynb`** | The same erosion approach written for **Google Colab** (image uploaded with `google.colab.files`, threshold 175). |

> The 43 × 43 element is created with `cv2.getStructuringElement(cv2.MORPH_OPEN, …)`.
> The shape argument expects a `MORPH_*` shape constant, and `cv2.MORPH_OPEN` has the
> same value (2) as `cv2.MORPH_ELLIPSE`, so the element is in fact **elliptical**.

### Practical exam (`CodigosPrepI/ProvaPratica_Prepi-MaicoTriaca.ipynb`)

**(a) Filter the circles in Fig. 9.43 using morphological operations written by hand.**

The solution applies a **dilation followed by an erosion**, both with a **61 × 61 disk
structuring element of radius 30** (`skimage.draw.circle`), the radius suggested by
Gonzalez & Woods for this figure:

- `dilatacao` binarizes the image with **Otsu's method**. It then sets a pixel to the
  maximum whenever the structuring element overlaps any foreground pixel. Because the
  circles are dark, dilating the bright background swallows every circle smaller than
  the disk.
- `erosao` then sets a pixel only when the structuring element fits **entirely** inside
  the foreground. This restores the large circles to their **original shape**, which
  fixes the shrinkage seen in the erosion-only solution of Assignment 2.
- Each operation discards a border of 30 pixels on every side, so the 600 × 600 input
  becomes a 480 × 480 result.

**(b) Extract the edges of the remaining circles using the hand-written 2-D convolution.**

The binary result is scaled back to `[0, 255]` and convolved with the **Laplacian**
kernel through `convolucao_2d`, which leaves only the **contours** of the large circles.

```
fig943.tif ─▶ Otsu binarization ─▶ dilation (disk r=30) ─▶ erosion (disk r=30)
                                                                  │
          circle contours ◀── Laplacian convolution ◀── scale to 0–255
```

---

## Tech stack

- **Python 3.8.5** in Jupyter Notebook (local environment named `PrepI_aula`)
- **NumPy**: all the hand-written algorithms and the FFT (`np.fft`)
- **Matplotlib**: image display and figure export
- **OpenCV** (`opencv-python`): image I/O, grayscale conversion, Otsu thresholding,
  structuring elements, and the built-in operations used for comparison
- **Pillow**: image loading in the histogram notebook
- **scikit-image**: `skimage.draw.circle` for the disk structuring element
- **Google Colab**: `Questao_2.ipynb` only

---

## How to run

1. Create a Python environment and install the dependencies:

   ```bash
   pip install numpy matplotlib opencv-python pillow jupyter "scikit-image<0.19"
   ```

   `skimage.draw.circle` was removed in scikit-image 0.19, and scikit-image 0.18 only
   supports older Python versions, so Python 3.8 matches the original environment. On a
   newer scikit-image, replace `circle(30, 30, 30)` with `disk((30, 30), 30)`.

2. Start Jupyter from the folder that holds the images:

   ```bash
   cd CodigosPrepI
   jupyter notebook
   ```

> **Notes**
> - The notebooks load images **by bare file name** from the current directory, and the
>   images are only in `CodigosPrepI/`. To run the notebooks in `Trabalho 1/` or
>   `Trabalho 2/`, copy the images into those folders first.
> - The exam notebook opens `"Fig943.tif"`, but the file is named `fig943.tif`. This works
>   on Windows, where the notebooks were written, but on Linux or macOS the name has to
>   match.
> - The algorithms use pure-Python loops on purpose, so the 61 × 61 morphological
>   operations on a 600 × 600 image take a while to run.

---

## References

- Gonzalez, R. C., & Woods, R. E. *Digital Image Processing*. Pearson. Source of
  Fig. 9.43 and of the morphological filtering approach.
- [NumPy FFT](https://numpy.org/doc/stable/reference/routines.fft.html) — `fft2`, `fftshift`, `ifft2`
- [OpenCV](https://docs.opencv.org/) — image I/O, thresholding and morphology
- [scikit-image `draw`](https://scikit-image.org/docs/stable/api/skimage.draw.html) — disk structuring element
