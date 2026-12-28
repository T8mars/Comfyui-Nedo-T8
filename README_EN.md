# NeDO (T8) · By T8star

[简体中文](README.md)　|　**English**　·　[Model](https://huggingface.co/t8star/Nedo-Comfy)　·　[Windows guide (Chinese)](docs/Windows.md)

Run [NeDO](https://github.com/zhojyu/nedo) cloth and soft-body simulations inside ComfyUI. Five native nodes load weights and scenes, run the solver, preview frames and export NPZ or MP4 files. The separate Windows workbench includes a trainer.

## Simulation gallery

All three simulations used `weights_500000.pt`. Select a scene name for its workflow or MP4 for the video at the original frame rate.

| [Spinning sphere](example_workflows/sphere.json) · [MP4](docs/media/sphere.mp4?raw=true) | [Stitched dress](example_workflows/stitched-garment.json) · [MP4](docs/media/stitched-garment.mp4?raw=true) | [Layered beam](example_workflows/tetrahedral-beam.json) · [MP4](docs/media/layered-beam.mp4?raw=true) |
| :---: | :---: | :---: |
| ![Five colored cloth layers drape over a sphere, twist as it spins and settle again](docs/media/sphere.gif) | ![The hem of a stitched dress swings as the mannequin dances the rumba](docs/media/stitched-garment.gif) | ![A beam with alternating stiff and flexible bands bends under gravity and springs back](docs/media/layered-beam.gif) |

## Quick start

1. In ComfyUI Manager, search for **NeDO (T8)** from `t8star`, install it and restart. Use an NVIDIA GPU with CUDA-enabled PyTorch and Python 3.12. Manual installation is described below.
2. Download [weights_500000.pt](https://huggingface.co/t8star/Nedo-Comfy/resolve/main/weights_500000.pt) to `ComfyUI/models/nedo/` and refresh the model list.
3. Drag [sphere.json](example_workflows/sphere.json) into ComfyUI, select the checkpoint and run the workflow. The first run compiles GPU kernels.

[Sphere](example_workflows/sphere.json) and [layered beam](example_workflows/tetrahedral-beam.json) only need the checkpoint. For [stitched garments](example_workflows/stitched-garment.json) and [basketball](example_workflows/basketball.json), download the [upstream examples](https://github.com/zhojyu/nedo#inference) and set `asset_root` to the extracted directory containing `rumba` and `basketball`.

<details>
<summary>Manual installation and updates</summary>

Run these commands from the ComfyUI root using its Python interpreter. On Windows portable builds replace `python` with `..\python_embeded\python.exe`.

```shell
git clone https://github.com/T8mars/Comfyui-Nedo-T8.git custom_nodes/Comfyui-Nedo-T8
python -m pip install -r custom_nodes/Comfyui-Nedo-T8/requirements.txt
```

For Git installs run `git -C custom_nodes/Comfyui-Nedo-T8 pull --ff-only`, reinstall dependencies and restart. For Manager installs use Manager to update. Keep one copy of the nodes.

</details>

## ComfyUI workflow

In the [sphere workflow](example_workflows/sphere.json), change `first_frame` from `0` to `93` to preview the cloth at 3.1 seconds, as shown below. Turn on `encode_video` in the export node to save an MP4.

![ComfyUI graph connecting weights and scene inputs to NeDO, with separate branches for frame preview and export](docs/media/comfyui-sphere.png)

Connect the preview node's `IMAGE` output to Preview Image. Rollouts go to `ComfyUI/output/nedo/` and exports to `ComfyUI/output/nedo_exports/`.

## Standalone Windows workbench

The [Windows workbench](docs/Windows.md) includes the trainer. Its updater replaces application files only. The ComfyUI nodes run independently of the workbench.

| Simulation and frame preview | Dataset checks and checkpoint settings |
| :---: | :---: |
| ![Windows workbench showing frame 94 of the sphere simulation and the MP4 export control](docs/media/windows-workbench.png) | ![Trainer showing garment and motion cache checks, target steps, save interval and resume settings](docs/media/windows-trainer.png) |

## Credits and terms

Based on [Neural Deformable Optimizer](https://github.com/zhojyu/nedo). Code is licensed under [Apache-2.0](LICENSE). The T8star checkpoint is for non-commercial research. Example assets and training data have separate terms. See the [upstream guidance](https://github.com/zhojyu/nedo/issues/3#issuecomment-7509725111) and [NOTICE](NOTICE).

---

[Bilibili](https://space.bilibili.com/385085361) · [YouTube](https://www.youtube.com/@T8star-Aix/) · [API](https://api.seedance.nz/sign-up?aff=5f4w) · [Free gallery](https://www.openzhenzhen.com) · [AI apps](https://www.runninghub.ai/zh-cn/user-center/1907375370302308353/userPost?inviteCode=rh-v1121) · [ComfyUI bundle](https://pan.quark.cn/s/264edb7e36bd) · [Hugging Face](https://huggingface.co/t8star)
