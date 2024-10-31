

1. 在/root/myenvs环境中安装numpy
```bash
# 首先激活环境
conda activate /root/share/pre_envs/pytorch2.1.2cu12.1

# 创建一个目录/root/myenvs，并将包安装到这个目录下
mkdir -p /root/myenvs
pip install <somepackage> --target /root/myenvs
pip install -t /root/myenvs numpy
```

![[Pasted image 20241031150459.png]]
2. 编写测试test_numpy.py
test_numpy.py文件
```python
# test_numpy.py

# 设置 Python 路径，包含你安装 numpy 的目录
import sys
sys.path.insert(0, '/root/myenvs')

# 引用 numpy 包
import numpy as np

# 使用 numpy
arr = np.array([1, 2, 3, 4, 5])
print(arr)
```
3. 在上述环境中，引用已安装好的numpy，并测试test_numpy.py通过
![[Pasted image 20241031151221.png]]
