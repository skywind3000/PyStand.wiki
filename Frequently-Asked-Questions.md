## PyQt 包含中文路径运行失败怎么办？

解决方案看这里：

- https://github.com/skywind3000/PyStand/issues/6

按照里面的提示，手动设置下 qt plugin 目录的路径就可以用中文了。

## Win7 上面有没有办法用 Python 3.10 ？

可以的：

- https://github.com/NulAsh/cpython

这个人把 python3.9, python3.10 移植回 win7 了。有 embeded 版本。

## 使用 runtime 里面的 python.exe 找不到 site-packages 里的库？

完全可以用 runtime 里的 python.exe 来当作命令行版本的解释器来调试，需要修改下 runtime 里的：

    python38._pth

根据版本号也有可能是 python39._pth 之类，将最后一行取消注释：

    # import site

再加上两行 `..` 和 `../site-packages` 变为：

```python
python38.zip
../site-packages
.
..
import site
```

那么直接启动 `runtime/python.exe` 就能默认 import 到 site-packages 下面的东西了。
