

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
