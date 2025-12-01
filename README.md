# NVIDIA Driver and CUDA installation (Linux)


### CUDA installation
Follow the instructions at: https://developer.nvidia.com/cuda-downloads </br>

Now you need to add CUDA to the path (just like adding environment variables in Windows):<br>

Add CUDA to the path: `echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.bashrc` <br>
Add shared libraries to the path: `echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc` <br>

Read the new config: `source ~/.bashrc` <br>

Verify installation by typing `nvcc --version`
