# redroid-mirror

把 [redroid](https://github.com/remote-android/redroid-doc) 官方镜像经 GitHub Actions
转推到本仓库的 GHCR，国内环境用 `ghcr.m.daocloud.io` 加速拉取。

## 构建

仓库 push 到 `main` 或手动 `workflow_dispatch` 触发，矩阵构建：

- `14.0.0_64only-latest`
- `16.0.0_64only-latest`

## 国内拉取

```bash
docker pull ghcr.m.daocloud.io/sxkiss/redroid-mirror:14.0.0_64only-latest
```

## 运行（需宿主机加载 binder 内核模块）

```bash
sudo modprobe binder_linux devices="binder,hwbinder,vndbinder"
sudo modprobe ashmem_linux

docker run -itd --privileged --restart unless-stopped \
  --name redroid \
  -v ~/redroid/data:/data \
  -p 5555:5555 \
  ghcr.m.daocloud.io/sxkiss/redroid-mirror:14.0.0_64only-latest \
  androidboot.redroid_width=1080 \
  androidboot.redroid_height=1920 \
  androidboot.redroid_dpi=480 \
  androidboot.redroid_gpu_mode=guest

adb connect 127.0.0.1:5555
```

ARM-only 应用依赖镜像内置的 libndk_translation 转译，无需额外处理。

## 注意

- GHCR 包默认 private；如需公开拉取，在 GitHub 包设置里改可见性
- 不要对公网暴露 5555 adb 端口
