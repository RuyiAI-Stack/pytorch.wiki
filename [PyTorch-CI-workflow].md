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
git remote set-url origin git@github.com:RuyiAI-Stack/pytorch.git && \
  git fetch origin  && \
  git checkout origin/riscv -b riscv || git checkout riscv && \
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
  MAX_JOBS=$(nproc) python setup.py 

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

git remote set-url origin git@github.com:RuyiAI-Stack/pytorch.git && \
  git fetch origin  && \
  git checkout origin/riscv -b riscv || git checkout riscv && \
  COMMIT=$(git rev-parse HEAD) && \
  git checkout $(COMMIT) && \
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
pip install -r torch.wheel

# run test
cd /home/jenkins/pytorch
    python test/run_test.py 
# or specially case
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