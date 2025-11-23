# CUDA Final Boss – A Practical Survival Guide for Ubuntu

> ML Engineer’s true final boss: installing CUDA without nuking your system.

This repo is a **minimal, practical guide** to getting NVIDIA drivers + CUDA working on Ubuntu *without* endless reinstall loops, black screens, and broken desktops.

It won’t solve every edge case in the universe.  
But it will give you:

- A **clear mental model** of what’s going on
- A **safe “golden path”** install strategy
- A **diagnostic script** to see what’s actually installed
- Quick checks for **PyTorch / TensorFlow** CUDA visibility

---

## 1. Core idea: keep it simple

On Ubuntu, there are 3 main pieces to care about:

1. **NVIDIA driver** – kernel module + `nvidia-smi`
2. **CUDA toolkit** – `nvcc`, headers, libs in `/usr/local/cuda-*`
3. **Your ML framework** – PyTorch / TF / JAX wheels compiled for a specific CUDA version

**Goal:**  
Let the **OS manage the driver**, let **pip/conda manage the framework**, and only install the **system CUDA toolkit** if you *actually* need `nvcc` (e.g., custom kernels).

Golden rules:

- Don’t mix **Ubuntu’s `nvidia-driver-*`** with random `.run` installers.
- Don’t install 3 different CUDA toolkits “just in case”.
- If you’re unsure → **use Docker** with NVIDIA’s CUDA images.

---

## 2. Recommended setup (bare metal, Ubuntu)

### 2.1. Step 0 – Check your GPU is visible

```bash
lspci | grep -i nvidia
