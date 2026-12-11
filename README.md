# Hi3519DV500 星闪摄像机预编译工具

已有电鸿摄像机镜像的 Hi3519DV500 可以直接使用这两个程序取流和读取状态，省去搭建交叉编译环境和重编系统的步骤。

| 文件 | 用途 |
| --- | --- |
| [`bin/nearlink_camera_stream`](bin/nearlink_camera_stream) | 通过 Camera Lite 取 H.264/H.265 码流，输出到文件或本地 Unix socket |
| [`bin/nearlink_camera_control`](bin/nearlink_camera_control) | 读取摄像机状态，处理图像和网络参数设置 |
| [`S83nearlink`](S83nearlink) | 按顺序加载 WS73 驱动，等 `/dev/hwsle` 就绪后启动广播程序 |

## 适用环境

- Hi3519DV500，AArch64，Linux `5.10.165`，SPC010 电鸿环境和 musl 用户态。
- 视频程序使用板载 Camera Lite 和 MPP 库。项目实测采用 OS04A10 传感器及 MPP `V1.0.1.0 B040`，长流配置为 H.265、1280×720、15 fps、900 kbit/s。
- 请沿用板载系统、相机配置和 HAL。先确认 `media_server` 已运行，传感器能正常出图。

## 安装和试用

在电脑上进入本目录校验文件，将下面的 `CAMERA` 变量改成板卡地址。也可以用 SFTP 将两个程序传到板卡的 `/tmp/`。

```sh
sha256sum -c SHA256SUMS
CAMERA=root@camera-ip
scp bin/nearlink_camera_stream bin/nearlink_camera_control "$CAMERA:/tmp/"
ssh "$CAMERA"
```

在板卡上以 root 执行。已有相同程序时，先另存原文件。独立取流前，先停止正在运行的预览，以便释放编码通道。

```sh
uname -m
uname -r
test -e /lib/ld-musl-aarch64.so.1
pidof media_server
mkdir -p /userdata/camera_stage_f
cp /tmp/nearlink_camera_stream /tmp/nearlink_camera_control /userdata/camera_stage_f/
chmod 0755 /userdata/camera_stage_f/nearlink_camera_stream /userdata/camera_stage_f/nearlink_camera_control
/userdata/camera_stage_f/nearlink_camera_control status
/userdata/camera_stage_f/nearlink_camera_stream /tmp/nearlink-test.h265 5 1280 720 15 h265 900
ls -l /tmp/nearlink-test.h265
```

秒数后的参数依次是宽、高、帧率、编码和码率（kbit/s）。生成的裸码流可复制到电脑播放，例如 `ffplay -f hevc nearlink-test.h265`。需要 H.264 时，将编码参数改成 `h264`，文件扩展名改成 `.h264`，播放格式使用 `-f h264`。

## 接入 WS73 星闪链路

通过控制端扫描和预览前，需从板卡配套资料或驱动提供方取得以下文件。WS73 资料可从[赛事附件入口](https://power-iot.openatom.tech/explore/journalism/detail/5691297539302338560)查找，具体版本以所用模组和摄像机镜像为准。

| 另行准备 | 板端位置和要求 |
| --- | --- |
| `plat_soc.ko`、`sle_soc.ko` | 放在 `/userdata/ws73/`。Hi3519 移植用 ARM64、USB、SLE 配置，vermagic 为 `5.10.165 SMP mod_unload aarch64`。驱动还需要与当前内核 ABI 匹配。 |
| `ws73_cfg.ini` | 放在 `/etc/ws73_cfg.ini`，使用对应模组的配置。 |
| `ws73.bin`、`wifi_cali.bin`、`btc_cali.bin`、`wow.bin` | 放在 `/etc/ws73/`，WS73E 对应 SDK 的 `firmware/e/`。 |
| `sle_camera_advertiser` | 放在 `/userdata/ws73/` 并赋予执行权限。使用与本项目控制端协议匹配、从 `/userdata/camera_stage_f/` 调用视频及控制程序的版本。 |

文件齐备后，将 `S83nearlink` 复制到 `/etc/init.d/` 并赋予执行权限。板卡以该目录中的脚本启动服务时，可沿用这一入口开机加载。手动启动和检查用以下命令。

```sh
/etc/init.d/S83nearlink start
ls -l /dev/hwsle
pidof sle_camera_advertiser
tail -n 30 /tmp/nearlink-advertiser.log
```

启动时只保留一个占用 `/dev/hwsle` 的 Host 程序。驱动已加载时，脚本会沿用当前模块。更换模块可在停用旧程序后通过重启生效。
