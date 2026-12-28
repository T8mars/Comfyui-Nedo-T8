# NeDO (T8) · By T8star

**简体中文**　|　[English](README_EN.md)　·　[模型下载](https://huggingface.co/t8star/Nedo-Comfy)　·　[Windows 工作台](docs/Windows.md)

在 ComfyUI 内直接运行 [NeDO](https://github.com/zhojyu/nedo) 布料和弹性体仿真。5 个原生节点覆盖权重加载、场景配置、仿真、逐帧预览及 NPZ / MP4 导出。独立 Windows 工作台另含训练器。

## 仿真效果

三个场景均使用 `weights_500000.pt` 运行。点击场景名查看工作流，点击 MP4 获取原帧率视频。

| [旋转球上的五层布](example_workflows/sphere.json) · [MP4](docs/media/sphere.mp4?raw=true) | [缝合连衣裙](example_workflows/stitched-garment.json) · [MP4](docs/media/stitched-garment.mp4?raw=true) | [分层梁弯曲](example_workflows/tetrahedral-beam.json) · [MP4](docs/media/layered-beam.mp4?raw=true) |
| :---: | :---: | :---: |
| ![五层彩色布料落到球面上，随球旋转后重新垂落](docs/media/sphere.gif) | ![伦巴舞步中，拼接连衣裙的裙摆随身体摆动](docs/media/stitched-garment.gif) | ![不同刚度的蓝黄分层梁在重力下弯曲并回弹](docs/media/layered-beam.gif) |

## 快速开始

1. 在 ComfyUI Manager 搜索 **NeDO (T8)**，核对发布者 `t8star`，安装后重启。需要 NVIDIA GPU、CUDA 版 PyTorch 和 Python 3.12。手动安装见下方。
2. 下载 [weights_500000.pt](https://huggingface.co/t8star/Nedo-Comfy/resolve/main/weights_500000.pt)，放入 `ComfyUI/models/nedo/`，刷新模型列表。
3. 拖入 [sphere.json](example_workflows/sphere.json)，在“NeDO 加载权重”中选中该文件并执行。首次运行需编译 GPU 内核。

[旋转球](example_workflows/sphere.json) 和 [分层梁](example_workflows/tetrahedral-beam.json) 只需权重。[缝合服装](example_workflows/stitched-garment.json) 和 [篮球](example_workflows/basketball.json) 还需[上游示例数据](https://github.com/zhojyu/nedo#inference)。解压后将 `asset_root` 指向含 `rumba`、`basketball` 等子目录的文件夹。

<details>
<summary>手动安装与更新</summary>

在 ComfyUI 根目录使用其自带的 Python。若使用便携版，请将下方 `python` 换成 `..\python_embeded\python.exe`。

```shell
git clone https://github.com/T8mars/Comfyui-Nedo-T8.git custom_nodes/Comfyui-Nedo-T8
python -m pip install -r custom_nodes/Comfyui-Nedo-T8/requirements.txt
```

手动安装的节点可执行 `git -C custom_nodes/Comfyui-Nedo-T8 pull --ff-only` 后重新安装依赖并重启。已用 Manager 安装时直接在 Manager 更新。只保留一份节点。

</details>

## ComfyUI 工作流

在 [旋转球示例](example_workflows/sphere.json) 中，将“预览帧”的 `first_frame` 从 `0` 改为 `93`，即可查看下图中第 3.1 秒的布料形态。需要视频时，打开“导出轨迹”的 `encode_video`。

![ComfyUI 中加载权重和场景后运行 NeDO 仿真，结果分别接入预览帧和导出轨迹](docs/media/comfyui-sphere.png)

预览节点输出标准 `IMAGE`，可接“预览图像”。轨迹写入 `ComfyUI/output/nedo/`，导出文件写入 `ComfyUI/output/nedo_exports/`。

## Windows 独立整合包

[工作台使用指南](docs/Windows.md) · 训练器仅在整合包中提供。ComfyUI 节点可独立推理，无需启动工作台。整合包自动更新仅替换程序文件。

| 场景仿真与逐帧预览 | 训练数据检查与断点续训 |
| :---: | :---: |
| ![粉白色工作台中查看旋转球仿真的第 94 帧和 MP4 导出入口](docs/media/windows-workbench.png) | ![训练器中检查服装和动作缓存，设置目标步数、保存间隔及续训断点](docs/media/windows-trainer.png) |

## 来源与使用范围

基于 [Neural Deformable Optimizer](https://github.com/zhojyu/nedo)，代码遵循 [Apache-2.0](LICENSE)。本项目提供的复训权重仅供非商业研究。示例数据和训练素材受各自条款约束，详见[作者说明](https://github.com/zhojyu/nedo/issues/3#issuecomment-7509725111)与 [NOTICE](NOTICE)。

---

[B 站](https://space.bilibili.com/385085361) · [YouTube](https://www.youtube.com/@T8star-Aix/) · [API](https://api.seedance.nz/sign-up?aff=5f4w) · [免费画廊](https://www.openzhenzhen.com) · [在线 AI 应用](https://www.runninghub.ai/zh-cn/user-center/1907375370302308353/userPost?inviteCode=rh-v1121) · [ComfyUI 整合包](https://pan.quark.cn/s/264edb7e36bd) · [Hugging Face](https://huggingface.co/t8star)
