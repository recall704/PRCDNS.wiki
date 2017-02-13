由于某些原因，你不想直接在自己的电脑上运行 PRCDNS，而是想用 docker 的方式运行。

## 1. 自己 build

```
git clone https://github.com/recall704/PRCDNS.git
cd prcdns
docker build -t prcdns:latest .
docker run -p 3535:3535 -d --name prcdns prcdns:latest
```

## 2. 使用已经编译好的镜像

```
docker run -p 3535:3535 -d --name prcdns win7/prcdns
```