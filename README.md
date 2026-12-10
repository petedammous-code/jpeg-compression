# JPEG compression from scratch

A rebuild of the main steps of JPEG image compression with NumPy.

- Split an RGB image into 8×8 blocks
- 2D **DCT** on each block (move to the frequency domain)
- **Quantization** with a quality matrix
- **Zig-zag** scan and a compact storage format, with the real compression rate
- Decoding and quality measurement (PSNR)
- Extensions: **YCbCr** colour space and **chroma subsampling**, compared with plain RGB

Everything is in [`jpeg_compression.ipynb`](jpeg_compression.ipynb) (written in French). `image.png` is the test image.

## Run
```bash
pip install numpy scipy matplotlib pillow jupyter
jupyter notebook jpeg_compression.ipynb
```
