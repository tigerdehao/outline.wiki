1. 安装依赖
sudo apt update

sudo apt install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

---
2. 添加 Docker GPG Key（清华源）
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu/gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

sudo chmod a+r /etc/apt/keyrings/docker.gpg

---
3. 添加 Docker 清华 apt 源
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/ubuntu \
  $(lsb_release -cs) stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

---
4. 更新 apt
sudo apt update

---
5. 安装 Docker
sudo apt install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin

---
6. 启动 Docker
sudo systemctl enable docker
sudo systemctl start docker
验证：
sudo systemctl status docker

---
7. 配置免 sudo
sudo usermod -aG docker $USER
生效：
newgrp docker
或者重新登录。

---
8. 测试 Docker
docker version
9. 推荐配置 Docker 镜像加速
编辑：
sudo mkdir -p /etc/docker
sudo vim /etc/docker/daemon.json
写入：
{
  "registry-mirrors": [
    "https://docker.1ms.run",
    "https://dockerproxy.com",
    "https://hub.rat.dev"
  ]
}
然后：
sudo systemctl daemon-reload
sudo systemctl restart docker
10. 适合 ROS2 / ARM64 的推荐额外组件
建议安装：
sudo apt install -y \
    qemu-user-static \
    binfmt-support
用于：
-  ARM64 Docker 
-  buildx 
-  多架构编译
11. Docker启动失败
iptables: Failed to initialize nft: Protocol not supported
mnl.c:61: Unable to initialize Netlink socket: Protocol not supported
failed to create NAT chain DOCKER
修改iptable
update-alternatives --set iptables /usr/sbin/iptables-legacy
update-alternatives --set ip6tables /usr/sbin/ip6tables-legacy
# 确认 
iptables --version 
# 输出应该是 
iptables v1.8.x (legacy)  
# 重启docker 
systemctl daemon-reload 
systemctl restart docker 
systemctl status docker
12. image/container目录迁移步骤
12.1 停止服务
systemctl stop docker
systemctl stop containerd
12.2 新建目标目录（示例：/mnt/sd/docker-data，改成你实际路径）
mkdir -p /userdata/.docker-data  修改为你要转移的目标目录
mkdir -p /userdata/.containerd-data 修改为你要转移的目标目录
chown -R root:root /userdata 修改为你要转移的目标目录
chmod 711 /userdata
12.3 迁移原有数据（rsync 保留权限、硬链接、扩展属性）
#迁移docker旧数据
rsync -aHAXP /var/lib/docker/ /userdata/.docker-data/ 修改为你要转移的目标目录

#迁移containerd镜像快照数据（29版本必须迁移，否则镜像丢失）
rsync -aHAXP /var/lib/containerd/ /userdata/.containerd-data/ 修改为你要转移的目标目录
12.4 修改 docker 配置 /etc/docker/daemon.json
{
  "data-root": "/userdata/.docker-data",
  "features": {
    "containerd‑snapshotter": true
  }
}
如果已经有其他配置项，逗号分隔，JSON 严格不能有末尾逗号。 校验配置语法：dockerd --validate
12.5 修改 containerd 配置 /etc/containerd/config.toml
找到root = "/var/lib/containerd"，修改为新路径：
root = "/userdata/.containerd-data"
state = "/run/containerd"
⚠️29 版本镜像实际层存在这里，不改这个，镜像仍然写原来系统盘。
12.6 重启服务
systemctl daemon-reload
systemctl stop containerd
systemctl stop docker
systemctl start containerd
systemctl start docker
12.7 验证是否生效
#查看docker data‑root
docker info | grep "Data Root"

#查看containerd实际根目录
containerd config dump | grep "^root ="

#检查镜像容器是否正常
docker images
docker ps -a
全部正常后，确认业务没问题，再删除旧目录做释放：
#确认全部正常后再执行
rm -rf /var/lib/docker
rm -rf /var/lib/containerd