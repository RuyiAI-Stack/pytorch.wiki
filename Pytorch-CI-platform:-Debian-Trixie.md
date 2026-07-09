# Docker OS

docker pull debian:trixie

# install openblas(0.3.33)
Adding below to `/etc/apt/sources.list.d/debian.sources`

```shell
Types: deb
URIs: https://community-ci.openruyi.cn/misc/ruyici/
Suites: trixie
Components: main
Signed-By: /usr/share/keyrings/debian-archive-keyring.pgp
Trusted: yes

```
then

```shell
 apt install libopenblas-dev=0.3.33+ds-3+deb13u1 
```

# env
```shell
(pip) jenkins@9dfb256dd591:~/pytorch-iscas-ci/scripts$ python3 collect_env.py                                                      
Collecting environment information...                            
PyTorch version: 2.13.0a0+gitc499734                             
Is debug build: False
CUDA used to build PyTorch: None                                 
ROCM used to build PyTorch: N/A

OS: Debian GNU/Linux 13 (trixie) (riscv64)                                                                                                                                                                                                                          
GCC version: (Debian 14.2.0-19) 14.2.0                                                                                                                                                                                                                              
Clang version: 19.1.7 (3+b1)                                                                                                                                                                                                                                        
CMake version: version 3.31.6                                                                                                      
Libc version: glibc-2.41                                                                                                           

Python version: 3.13.5 (main, Jun 25 2025, 18:55:22) [GCC 14.2.0] (64-bit runtime)                                                 
Python platform: Linux-6.6.63-cloud-riscv64-with-glibc2.41                                                                         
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

# CI stat

## core test
```python
null
```
## full test

```python
   "cpython/v3_13/test_builtin.py::PtyTests::test_input_no_stdout_fileno",                                                                                                                                                                                         
    "cpython/v3_13/test_enum.py::TestStdLib::test_pydoc",                                                                                                                                                                                                           
    "cpython/v3_13/test_exceptions.py::ExceptionTests::testSettingException",                                                                                                                                                                                       
    "inductor/test_compile_worker.py::TestCompileWorker::test_shutdown_terminates_sidecar_worker_pool",                                                                                                                                                             
    "inductor/test_compile_worker.py::TestCompileWorkerWithTimer::test_shutdown_terminates_sidecar_worker_pool",                                                                                                                                                    
    "inductor/test_compiled_autograd.py::TestCompiledAutograd::test_accumulate_grad_polyfill_case_1_1",                                                                                                                                                             
    "inductor/test_compiled_autograd.py::TestCompiledAutograd::test_aot_bwd_gm_runnable",                                                                                                                                                                           
    "inductor/test_compiled_autograd.py::TestCompiledAutograd::test_autograd_cpp_node_data_dependent_is_traceable_True",          
    "inductor/test_extension_backend.py::ExtensionBackendTests::test_open_device_registration"              
```