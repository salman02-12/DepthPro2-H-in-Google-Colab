# 📐 Apple Depth Pro 2 (DepthPro2-H) in Google Colab

This repository provides a streamlined, easy-to-use Google Colab notebook for running **Apple Depth Pro 2** (`DepthPro2-H`, `DepthPro2-L`, `DepthPro2-B`, and `DepthPro2-S`) along with the shared **DepthPro2-focal** estimator. Generate sharp metric depth maps (in meters) from any photo and temporally consistent depth maps from videos—complete with 16-bit grayscale PNGs for VFX/3D software (Blender, Nuke, After Effects), raw `.npz` files, and one-click ZIP downloads on a free Google Colab T4 GPU.

**🎥 Watch the Tutorial:** [How to Use](https://www.youtube.com/watch?v=fd5VypwMNEU)

**🚀 Run in Colab:** [Open Google Colab Notebook](https://colab.research.google.com/drive/1XYKzh4IZlFEBZT1gCvpl8nr-NKWJsWQi?usp=sharing)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salman02-12/DepthPro2-H-in-Google-Colab/blob/main/DepthPro2_H_CoinNoin.ipynb)
[![Get Pro](https://img.shields.io/badge/Get%20Pro-PayPal-blue?logo=paypal)](https://www.paypal.com/ncp/payment/SRFTC3XGAZL5E)

---
<img src="./thumbnail.png" width="100%" />

## ✨ Features Supported in this Notebook

This notebook packages Apple's complete `ml-depth-pro-2` image and video workflow into 5 automated cells:

1. **⚙️ Install Dependencies**: Installs Apple's `ml-depth-pro-2` package, `safetensors`, `matplotlib`, `pillow`, and `ffmpeg` automatically.
2. **🧠 Multi-Size Model Loader & Auto Precision**:
   * **4 Official Checkpoints:** Choose between `apple/DepthPro2-H` (872M – Best Quality), `DepthPro2-L` (334M), `DepthPro2-B` (97M), and `DepthPro2-S` (24M – Fastest), paired with the shared `apple/DepthPro2-focal` (23.5M) focal length estimator.
   * **Smart GPU Precision (`auto`):** Automatically selects `fp16` on Colab T4 GPUs, `bf16` on L4/A100/H100 GPUs, and `fp32` on CPU, with automatic VRAM cleanup when switching models.
3. **🖼️ Image Metric Depth Estimation**:
   * Upload any `.jpg`, `.png`, or `.webp` photo to preview a side-by-side Original vs. Inverse Depth comparison with exact min/median/max depth stats in meters.
   * **6 Colormaps:** Choose from `turbo`, `inferno`, `magma`, `plasma`, `viridis`, or `gray`.
   * **Automatic or Manual Focal Length:** Auto-reads EXIF data, predicts focal length with `DepthPro2-focal`, or accepts a custom `MANUAL_FOCAL_PX` value.
   * **Pro Export Formats:** Saves a colorized depth PNG, a **16-bit grayscale inverse-depth PNG** (ready for Blender, Nuke, and After Effects), and a compressed **`.npz` metric depth file** (in meters + focal length).
4. **🎬 Temporally Consistent Video Depth Estimation**:
   * Upload `.mp4`, `.mov`, or `.mkv` videos to run Apple's official `depth-pro-2 predict` CLI with smooth, flicker-free depth across frames.
   * **T4 VRAM Protection:** Automatically frees Cell 2's GPU memory before launching the CLI, with configurable `MODE` (`buffered` / `unbuffered`), `WINDOW` (default `8` for free 15 GB T4 GPUs), and `OVERLAP` controls.
   * **Inline Preview & Pro Outputs:** Re-encodes a browser-ready H.264 preview inside Colab and optionally exports 16-bit PNG frames (`--save-png16`) and `.npz` metric depth arrays (`--save-npz`).
5. **📦 One-Click ZIP Download**: Packages all generated color PNGs, 16-bit PNGs, `.npz` metric maps, and depth MP4 videos into `DepthPro2_results_CoinNoin.zip` and downloads it straight to your device.

## 🛠️ How to Use

1. Click the **Open in Colab** badge above.
2. Go to **Runtime > Change runtime type** in the top menu and ensure **T4 GPU** is selected.
3. Run **Cell 1 (Install Dependencies)** to install Apple Depth Pro 2 and `ffmpeg`.
4. Go to **Cell 2 (Download & Load DepthPro2 Model)**:
   * Pick your preferred model size from `MODEL_CHOICE` (`DepthPro2-H` for highest quality, `DepthPro2-L` / `DepthPro2-B` for balanced speed & memory, or `DepthPro2-S` for fastest processing).
   * Leave `PRECISION` on `auto` and click **Play**.
5. **For Photo Depth Estimation (Cell 3):**
   * Choose your `COLORMAP` (e.g., `turbo` or `gray`), leave `MANUAL_FOCAL_PX` at `0.0` for auto detection, and keep `SAVE_PNG16` and `SAVE_NPZ` checked if you need 3D/VFX files.
   * Click **Play** and upload your photo when prompted.
6. **For Video Depth Estimation (Cell 4):**
   * Keep `MODE` on `buffered`, `WINDOW` on `8`, and `OVERLAP` on `2` for smooth T4 performance (if you hit an Out of Memory error on 720p+ clips, lower `WINDOW` or switch to `DepthPro2-L`/`B`/`S` in Cell 2).
   * Click **Play** and upload your video file to preview the temporally consistent depth video right in the notebook. *(Note: Cell 4 clears Cell 2's in-memory model to free VRAM—if you want to run Cell 3 again afterward, re-run Cell 2 first.)*
7. **Download Everything (Cell 5):** Run **Cell 5** to zip all your image and video depth outputs into a single file and download it automatically.

## 🤝 Credits

* **Notebook Creator:** [@CoinNoin](https://www.youtube.com/@CoinNoin)
* **Codebase:** [Apple AIML Research / ml-depth-pro-2](https://github.com/apple-aiml-research/ml-depth-pro-2)
* **Pretrained Models:** [apple / DepthPro2-H](https://huggingface.co/apple/DepthPro2-H) & [apple / DepthPro2-focal](https://huggingface.co/apple/DepthPro2-focal)
