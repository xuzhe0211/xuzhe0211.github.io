---
title: 将Docker容器或镜像从一个主机迁移到另一个主机
dir:
  text: Docker
  link: true
  order: 2
category:
  - 后端基础
tag:
  - docker
  - 后端
---

docker save -o 是Docker中用于导出镜像的命令，主要作用是将一个或多个docker镜像打包成一个归档文件(通常是.tar文件)，方便在不同环境之间传输或备份镜像

## 基础语法
```bash
docker save -o <输出文件名> <镜像名>:<标签>
```
- -o:指定导出的文件路径和名称
- <镜像名>:<标签>:指定要导出的镜像名称和标签
- 支持多个镜像，可以导出多个镜像，空格分割 

### 导入镜像
导出的镜像可以通过 docker load恢复
```bash
docker load -i nginx_latest.tar
```
或者使用通道：
```bash
cat nginx_latest.tar | docker load
```
## 导出和导入容器状态
如果目的是复制某个特定时刻的容器及其内部的状态，则采用 docker export 与docker import的方式处理。这种方式会丢弃所有的历史记录以及元数据的信息，只保留当时的数据层快照：

```shell
# 从源主机上的指定容器导出文件系统作为一个tar归档文件
docker export -o container_backup.tar container_id_name

# 将这个tar包传送到新服务器之后再通过如下指令重新导入成一个新的无历史记录的镜像
cat container_backup.tar | docker import - imported_image_name
```
值得注意的是这种方法不会携带任何有关原始容器启动参数的信息，因此可能还需要手动调整这些设置以适应新的环境中。

## 复制持久化存储卷
当涉及到数据库或其他有状态服务时，通常更关心如何安全有效的转移关联的数据而不是应用本身。此时应该关注与拷贝挂载点所指向的实际物理路径下存放的内容而非直接操作容器对象。例如在安装Redis容器的例子中提到过使用volume选项指定了外部目录映射给定位置作为持久化的手段之一；那么只需简单的同步这两个地方之间的差异即可完成相应的部分工作；~~~~~~````````

`



<!-- [将Docker容器或镜像从一个主机迁移到另一个主机](https://un.csdn.net/72sppraomy) -->