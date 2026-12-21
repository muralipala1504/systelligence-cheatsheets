# CUDA on WSL2 — Driver and Toolkit Trap (Bare Metal Mastery Part 34)

## The Trap
`nvidia-smi` says `CUDA Version: 12.7`. That is the **driver capability**, not an installed compiler.
Driver 566.36 supports up to CUDA 12.7. `nvcc` is absent.

## 1. Verify the Driver
```bash
nvidia-smi
nvidia-smi --query-gpu=driver_version,memory.total,memory.used --format=csv

Expected: Driver 566.36, CUDA 12.7, RTX 3050 Laptop 4096 MiB, python3.11 using 1159 MiB.

2. Check the Toolkit

which nvcc
ls /usr/local/cuda*/bin/nvcc

Expected: not found / no such file or directory.

3. How WSL2 Bridges the GPU
Driver stays on Windows. Never install a Linux NVIDIA driver inside WSL2.

WSL2 exposes the GPU via /dev/dxg and libcuda.so.1.

Host driver: NVIDIA Driver 566.36.

4. Three Install Paths
Path	Result
Distro repo (dnf install cuda)	Wrong version, no WSL2 match
NVIDIA runfile (cuda_12.7_*.run)	Installs Linux driver, breaks WSL2
NVIDIA RHEL 9 CUDA repo	Correct path
5. Correct Toolkit Install (AlmaLinux 9.9 WSL2)

sudo dnf config-manager --add-repo https://developer.download.nvidia.com/compute/cuda/repos/rhel9/x86_64/cuda-rhel9.repo
sudo dnf install -y cuda-toolkit-12-7
export PATH=/usr/local/cuda/bin:$PATH
nvcc --version

Expected: Cuda compilation tools, release 12.7, V12.7.0.

6. Verify the Version Match

nvidia-smi --query-gpu=driver_version --format=csv

Driver 566.36 → CUDA 12.7 ceiling. Toolkit must not exceed 12.7.

7. Prove the GPU Is Live Without nvcc

python3.11 -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
python3.11 -c "import torch; print(torch.version.cuda)"

Expected: True NVIDIA GeForce RTX 3050 Laptop GPU and 12.7.
Verified with VoiceForge/Chatterbox 0.1.2 on PyTorch CUDA runtime.

8. When nvcc Is Required vs Not
No nvcc needed	nvcc required
PyTorch inference	Custom CUDA kernels
VoiceForge Chatterbox	Compiling from source
ollama runtime	NVIDIA samples
Prebuilt CUDA wheels	Nsight profiling
Inference runs without nvcc. Builds do not.

Reference Card
Driver: nvidia-smi → Driver 566.36, CUDA 12.7

Toolkit: which nvcc, nvcc --version

Install: RHEL 9 CUDA repo → cuda-toolkit-12-7 → export PATH

Prove GPU: torch.cuda.is_available(), torch.version.cuda, 1159 MiB in use

Rule: Driver present. Toolkit matched. GPU proven. Never install a Linux driver inside WSL2.
