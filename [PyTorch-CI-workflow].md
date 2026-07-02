This is a document describing the current workflow of PyTorch CI on riscv64.(On Debian tirxie)

# building on 2044 
```python
# export flags
export USE_CUDA=0
export USE_CUDNN=0
export USE_FAKELOWP=0
export USE_FBGEMM=0
export USE_MAGMA=0
export USE_MKLDNN=0
export USE_MPI=0
export USE_NCCL=0
export USE_NNPACK=0
export USE_PYTORCH_QNNPACK=0
export USE_QNNPACK=0
export USE_ROCM=0
export USE_XNNPACK=0
export USE_DISTRIBUTED=0
export VERBOSE=1

# git clone code
# ensure the commit id is the same with build phase
git remote set-url origin https://github.com/RuyiAI-Stack/pytorch.git && \
  git fetch origin  && \
  git checkout  -B riscv origin/riscv && \
  COMMIT=$(git rev-parse HEAD) && \
  git checkout $(COMMIT) && \
  git submodule sync --recursive && \
  git submodule update --init --recursive 

# enable venv
# need to config pip conf
python3 -m venv pip && \
  . pip/bin/activate && \
  #  upgrade
  pip install -U pip setuptools wheel packaging
  pip install -r requirements.txt
  MAX_JOBS=$(nproc) python setup.py bdist_wheel

# upload wheel then it was installed on K1 
```

# test on K1

```python
# export flags
export USE_CUDA=0
export USE_CUDNN=0
export USE_FAKELOWP=0
export USE_FBGEMM=0
export USE_MAGMA=0
export USE_MKLDNN=0
export USE_MPI=0
export USE_NCCL=0
export USE_NNPACK=0
export USE_PYTORCH_QNNPACK=0
export USE_QNNPACK=0
export USE_ROCM=0
export USE_XNNPACK=0
export USE_DISTRIBUTED=0
export VERBOSE=1

# HEAD: 499734baf19cdddf4d607aa53ae7d15ac4435a7
git remote set-url origin https://github.com/RuyiAI-Stack/pytorch.git && \
  git fetch origin  && \
  git checkout -B riscv  origin/riscv  && \
  git submodule sync --recursive && \
  git submodule update --init --recursive 

# 
python3 -m venv /home/jenkins/pip && \
  . /home/jenkins/pip/bin/activate 

pip install -U pip setuptools wheel packaging

# 
# sed -i 's|cuda-bindings|#cuda-bindings|g'  .ci/docker/requirements-ci.txt && \
#  sed -i 's|mkl==2024.2.0|#mkl==2024.2.0|g' .ci/docker/requirements-ci.txt && \
#  sed -i 's|mkl-static==2024.2.0|#mkl-static==2024.2.0|g' .ci/docker/requirements-ci.txt && \
#  sed -i 's|mkl-include==2024.2.0|#mkl-include==2024.2.0|g' .ci/docker/requirements-ci.txt 
pip install -r .ci/docker/requirements-ci.txt

# download torch wheel
# https://community-ci.openruyi.cn/misc/pytorch/pytorch/torch-2.13.0a0%2Bgitc499734-cp313-cp313-linux_riscv64.whl
pip install -r torch**.wheel

# run test
cd /home/jenkins/pytorch
    python test/run_test.py 

## only run core test
python pytorch/test/run_test.py --core -v 2>&1 | tee core-test.log

# or specially case
#  python test/test_ops.py TestCommonCPU TestMathBitsCPU -v
```

# env 

## env on 2044
```python
(.venv) jenkins@39abfd3b66a4:~/pytorch-src/pytorch-iscas-ci/scripts$ python collect_env.py 
Collecting environment information...                
PyTorch version: 2.13.0a0+gitc499734                 
Is debug build: False                                
CUDA used to build PyTorch: None                     
ROCM used to build PyTorch: N/A                      
                                                                 
OS: Debian GNU/Linux forky/sid (riscv64)             
GCC version: (Debian 15.3.0-1) 15.3.0                
Clang version: 21.1.8 (7+b1)                         
CMake version: version 3.31.6                        
Libc version: glibc-2.42                             
                                                                 
Python version: 3.13.14 (main, Jun 10 2026, 18:10:12) [GCC 15.2.0] (64-bit runtime)
Python platform: Linux-6.18.13-pkg1.oemulti-riscv64-with-glibc2.42
Is CUDA available: False
CUDA runtime version: No CUDA
CUDA_MODULE_LOADING set to: N/A
GPU models and configuration: No CUDA
Nvidia driver version: No CUDA
cuDNN version: No CUDA  
Is XPU available: False
HIP runtime version: N/A         
MIOpen runtime version: N/A
Is XNNPACK available: False                                                                                                       
Caching allocator config: N/A

CPU:
Architecture:                            riscv64
Byte Order:                              Little Endian
CPU(s):                                  64
On-line CPU(s) list:                     0-63
Vendor ID:                               0x5b7
Model name:                              thead,c920
CPU family:                              0x80000000090c0d00
Model:                                   0x2047000
Thread(s) per core:                      1
Core(s) per socket:                      64
Socket(s):                               1
ISA:                                     rv64imafdcv sscofpmf sstc svinval svnapot svpbmt zaamo zalrsc zawrs zba zbb zbc zbs zca zcb zcd zfa zfbfmin zfh zfhmin zicbom zicbop zicboz ziccrse zicntr zicond zicsr zifencei zihintntl zihintpause zihpm zve32f zve32x 
zve64d zve64f zve64x zvfbfmin zvfbfwma zvfh zvfhmin
L1d cache:                               4 MiB (64 instances)
L1i cache:                               4 MiB (64 instances)
L2 cache:                                32 MiB (16 instances)
L3 cache:                                64 MiB (1 instance)
NUMA node(s):                            1
NUMA node0 CPU(s):                       0-63
Vulnerability Gather data sampling:      Not affected
Vulnerability Ghostwrite:                Not affected
Vulnerability Indirect target selection: Not affected
Vulnerability Itlb multihit:             Not affected
Vulnerability L1tf:                      Not affected
Vulnerability Mds:                       Not affected
Vulnerability Meltdown:                  Not affected
Vulnerability Mmio stale data:           Not affected
Vulnerability Old microcode:             Not affected
Vulnerability Reg file data sampling:    Not affected
Vulnerability Retbleed:                  Not affected
Vulnerability Spec rstack overflow:      Not affected
Vulnerability Spec store bypass:         Not affected
Vulnerability Spectre v1:                Not affected
Vulnerability Spectre v2:                Not affected
Vulnerability Srbds:                     Not affected
Vulnerability Tsa:                       Not affected
Vulnerability Tsx async abort:           Not affected
Vulnerability Vmscape:                   Not affected

Versions of relevant libraries:
[pip3] mypy==1.16.0
[pip3] mypy_extensions==1.1.0
[pip3] numpy==2.1.2
[pip3] onnx==1.21.0
[pip3] onnx-ir==0.1.16
[pip3] onnxscript==0.6.2
[pip3] optree==0.13.0
[pip3] torch==2.13.0a0+gitc499734
[conda] Could not collect

(.venv) jenkins@39abfd3b66a4:~/pytorch-src/pytorch-iscas-ci/scripts$ gcc --version
gcc (Debian 15.3.0-1) 15.3.0
Copyright (C) 2025 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

## env on K1

```python
(pip) jenkins@451af089ee3e:~/pytorch-src/pytorch-iscas-ci/scripts$ python3 collect_env.py 
Collecting environment information...
PyTorch version: 2.13.0a0+gitc499734
Is debug build: False
CUDA used to build PyTorch: None
ROCM used to build PyTorch: N/A
                                                                 
OS: Debian GNU/Linux forky/sid (riscv64)
GCC version: (Debian 15.3.0-1) 15.3.0
Clang version: 21.1.8 (7+b3)         
CMake version: version 3.31.6
Libc version: glibc-2.42

Python version: 3.13.14 (main, Jun 10 2026, 18:10:12) [GCC 15.2.0] (64-bit runtime)
Python platform: Linux-6.6.63-cloud-riscv64-with-glibc2.42
Is CUDA available: False
CUDA runtime version: No CUDA
CUDA_MODULE_LOADING set to: N/A
GPU models and configuration: No CUDA
Nvidia driver version: No CUDA
cuDNN version: No CUDA
Is XPU available: False
HIP runtime version: N/A
MIOpen runtime version: N/A
Is XNNPACK available: False
Caching allocator config: N/A

CPU:
Architecture:        riscv64
Byte Order:          Little Endian
CPU(s):              8
On-line CPU(s) list: 0-7
Model name:          Spacemit(R) X60
Thread(s) per core:  0
Core(s) per socket:  0
Socket(s):           0
ISA:                 rv64imafdcv ime sscofpmf sstc svinval svnapot svpbmt zba zbb zbc zbs zca zcd zfh zfhmin zicbom zicboz zicntr zicond zicsr zifencei zihintpause zihpm zkt zve32f zve32x zve64d zve64f zve64x zvfh zvfhmin zvkt
Model name:          spacemit,x60
CPU family:          0x8000000058000001
Model:               0x1000000049772200
Thread(s) per core:  1
Core(s) per socket:  8
Socket(s):           1
CPU(s) scaling MHz:  100%
CPU max MHz:         1600.0000
CPU min MHz:         614.4000
L1d cache:           256 KiB (8 instances)
L1i cache:           256 KiB (8 instances)
L2 cache:            1 MiB (2 instances)

Versions of relevant libraries:
[pip3] mypy==1.16.0
[pip3] mypy_extensions==1.1.0
[pip3] numpy==2.1.2
[pip3] onnx==1.21.0
[pip3] onnx-ir==0.1.16
[pip3] onnxscript==0.6.2
[pip3] optree==0.13.0
[pip3] torch==2.13.0a0+gitc499734
[conda] Could not collect
              

                                                                                       

```


# pypi sources

```python
# refer to:

(pip) jenkins@b366e518dbaf:~/pytorch$ cat ~/.config/pip/pip.conf 
[global]
index-url = https://community-ci.openruyi.cn/pypi/riscv64/dev/+simple
trusted-host = community-ci.openruyi.cn
timeout = 60
only-binary = :all:


# or https://github.com/RuyiRepo/ruyirepo#pypi

```

# cases failed on K1

```python
 "test_ops.py::TestCommonCPU::test_noncontiguous_samples_linalg_lstsq_cpu_complex64",
    "test_ops.py::TestCommonCPU::test_python_ref__refs_bucketize_cpu_float16",
    "test_ops.py::TestCommonCPU::test_python_ref__refs_round_cpu_float16",
    "test_ops.py::TestCommonCPU::test_python_ref_meta__refs_remainder_cpu_uint8",
    "test_ops.py::TestMathBitsCPU::test_conj_view_linalg_matrix_rank_hermitian_cpu_complex64",
    "test_ops.py::TestMathBitsCPU::test_conj_view_ormqr_cpu_complex64",
    "test_ops.py::TestTagsCPU::test_tags_fft_rfftn_cpu_float32",
    "test_ops_fwd_gradients.py::TestFwdGradientsCPU::test_fn_fwgrad_bwgrad_view_copy_cpu_float64",
    "test_ops_fwd_gradients.py::TestFwdGradientsCPU::test_forward_mode_AD_masked_var_cpu_complex128",
    "test_ops_fwd_gradients.py::TestFwdGradientsCPU::test_forward_mode_AD_pca_lowrank_cpu_complex128",
    "test_ops_fwd_gradients.py::TestFwdGradientsCPU::test_inplace_forward_mode_AD_log_cpu_complex128",
    "test_ops_gradients.py::TestBwdGradientsCPU::test_fn_grad_linalg_cholesky_cpu_complex128",
    "test_ops_gradients.py::TestBwdGradientsCPU::test_fn_grad_pca_lowrank_cpu_complex128",
    "test_ops_gradients.py::TestBwdGradientsCPU::test_fn_grad_svd_lowrank_cpu_complex128",
    "test_ops_gradients.py::TestBwdGradientsCPU::test_fn_gradgrad_fmod_cpu_float64",
    "test_ops_gradients.py::TestBwdGradientsCPU::test_fn_gradgrad_pca_lowrank_cpu_complex128"
```

