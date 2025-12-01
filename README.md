# NVIDIA-driver-and-CUDA-installation
Shows how to install NVIDIA driver and CUDA in Linux


### CUDA installation
Follow the instructions at: https://developer.nvidia.com/cuda-downloads

</br>

Now you need to add CUDA to the path (just like adding environment variables in Windows):<br>

`export PATH=/usr/local/cuda/bin:$PATH` <br>
`export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH` <br>

`source ~/.bashrc` <br>

Veryfy installation by typing `nvcc --version`
