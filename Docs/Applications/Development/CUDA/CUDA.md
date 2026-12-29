# CUDA

CUDA (Compute Unified Device Architecture) is a parallel computing platform and programming model created by NVIDIA for running compute workloads on CUDA-enabled GPUs.

## Before installing CUDA

Verify that your NVIDIA GPU and driver are installed and working:

```bash
nvidia-smi
```

Check the [NVIDIA CUDA-enabled GPU list](https://developer.nvidia.com/cuda-gpus) and [CUDA Toolkit release notes](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html) to confirm which CUDA version your driver supports.

## Install CUDA Toolkit

Install the CUDA Toolkit via APT using one of these options:

- **Ubuntu / AnduinOS repository (simplest):**

```bash
sudo apt-get update
sudo apt-get install -y nvidia-cuda-toolkit
```

- **Latest NVIDIA official APT repository:** Follow the [NVIDIA CUDA Downloads](https://developer.nvidia.com/cuda-downloads) instructions for Linux -> x86_64/arm64 -> Ubuntu -> deb (network), then install `cuda-toolkit`.

If CUDA is installed under `/usr/local/cuda`, add it to `PATH` via `/etc/profile.d/cuda.sh` instead of overwriting `/etc/environment`:

```bash
cat << 'EOF' | sudo tee /etc/profile.d/cuda.sh > /dev/null
export PATH="/usr/local/cuda/bin${PATH:+:$PATH}"
export LD_LIBRARY_PATH="/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
EOF
source /etc/profile.d/cuda.sh
nvcc --version
```

## Install NVIDIA Container Toolkit

If you want GPU access inside Docker containers, see the [Docker guide](../Docker/Docker.md).

## Install cuDNN

Follow the [NVIDIA cuDNN Downloads](https://developer.nvidia.com/cudnn-downloads) page for your Ubuntu LTS release and architecture to add NVIDIA's APT keyring and install the current `cudnn` package (for example, `libcudnn9-*`).

## Install PyTorch with CUDA

Ubuntu 24.04+ and AnduinOS 2 enforce PEP 668, so install PyTorch inside a Python virtual environment rather than running bare `pip3 install`:

```bash
sudo apt-get install -y python3-venv
python3 -m venv ~/pytorch-env
source ~/pytorch-env/bin/activate
```

Then copy the matching CUDA wheel command from [PyTorch Get Started](https://pytorch.org/get-started/locally/) and run it inside the activated virtual environment.

## Verify your installation

### Driver

```bash
nvidia-smi
```

### CUDA compiler

```bash
nvcc --version
```

You can also compile and run a small `hello-world.cu` test:

```c
#include <stdio.h>

__global__ void helloCUDA()
{
    printf("Hello CUDA from thread %d in block %d!\n", threadIdx.x, blockIdx.x);
}

int main()
{
    helloCUDA<<<4, 8>>>();
    cudaDeviceSynchronize();
    return 0;
}
```

```bash
nvcc ./hello-world.cu -o hello-world && ./hello-world
```

### PyTorch CUDA availability

Inside your virtual environment (`source ~/pytorch-env/bin/activate`), run:

```bash
python3 -c "import torch; print(torch.cuda.is_available())"
```
