
# Docker Nvidia-with-Python-3.12 Builder

This repository contains Dockerfiles and build scripts to create optimized NVIDIA CUDA images with **Python 3.12** compiled from source. These images are designed for high-performance Machine Learning (ML) and AI workloads that require specific CUDA versions and a modern Python environment.



## 🚀 Features
* **NVIDIA CUDA & cuDNN Support:** Built on official NVIDIA devel images.
* **Python 3.12.x from Source:** Includes full support for `_ssl`, `_lzma`, `_sqlite3`, and `_ctypes`.
* **Optimized for ML:** Configured with `--enable-shared` for compatibility with vLLM, PyTorch, and JAX.
* **Ubuntu 24.04 (Noble Numbat):** Using the latest LTS base for modern library support.

## 📁 Repository Structure
Each branch corresponds to a specific CUDA version:
* `cuda-13.0.2-ubuntu24.04`
* `cuda-12.9.1-ubuntu24.04`
* `cuda-12.8.1-ubuntu24.04`
* `cuda-12.6.3-ubuntu24.04` (Main)

## 🛠️ Build Details
The images follow a 4-stage build process:
1. **Dependency Injection:** Installs all necessary build-libs for Python C-extensions.
2. **Source Compilation:** Compiles Python with `--enable-optimizations` and `--enable-shared`.
3. **System Integration:** Sets `update-alternatives` so `python` and `pip` point to the new install.
4. **Verification:** Validates that all critical Python modules are importable.

## 🏃 How to Use
To build a specific version locally:
```bash
docker build -t my-cuda-python:3.12 .

```

To run a container with GPU access:

```bash
docker run --gpus all -it vishva123/nvidia-cuda-12.6.3-cudnn-devel-ubuntu24.04-python-3.12:latest

```
---
