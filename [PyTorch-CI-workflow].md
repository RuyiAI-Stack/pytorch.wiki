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

# uplaod wheel and was installed to k1 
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

# if need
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

# cases failed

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

