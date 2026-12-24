安装所需要的包软件, 我的本机已经设置了 `HOMEBREW_NO_INSTALL_UPGRADE=1`, 所以直接复制粘贴下面的命令不会有问题

```bash
# 只能用 apt 装的
sudo apt install mininet frr traceroute
# 很多其他包就是这俩的依赖, 因此剩下的懒得懒了

# 可以用 brew 装的
brew install uv

# 没有安装的 (感觉也不需要的)
# xterm wireshark python-is-python3
```

然后照着 `README.md` 运行一下 `mn` 相关的命令

由于运行 `mn` 需要 `sudo`, 为了和 `uv` 兼容, 按照大肥鱼给的方法进行源码安装

```bash
git clone git@github.com:mininet/mininet.git --depth=1 ~/src/mininet
```

以后对于每个项目, 都执行如下命令

```bash
cd ~/your-project
uv venv
uv pip install ~/src/mininet

# 确认 shebang 指向 venv 的 python
head -n1 .venv/bin/mn
# 期望类似: #!/home/you/your-project/.venv/bin/python
```

我们实操创建一个 uv 环境试试:

```bash
uv venv
uv venv .venv --python 3.12
uv python pin 3.12
uv pip install ~/src/mininet

head -n1 .venv/bin/mn
# 输出应类似于 XXX/sdn-lab1/.venv/bin/python
```

实际运行一遍试试:

```bash
sudo .venv/bin/mn --topo linear,3
```
