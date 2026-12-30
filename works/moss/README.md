# MOSS Pro · Experiment gallery

[← Wentian Shen](../../README.md) · [ComfyUI workflow 4.2](https://civitai.red/models/3093027/moss-pro-or-comfyui-workflow-text-to-image-depth-pose-and-hi-res-refinement?modelVersionId=3538776) · [Six prompts and settings](prompts.md) · [Civitai gallery](https://civitai.red/posts/33490934)

在这组实验里，我把构图控制和后期放大分开比较。前两组固定提示词、种子和输出尺寸，只切换参考控制。第三组比较精修参数和放大顺序，最后一组测试放大模型对微小噪声的反应。

[Depth](#depth) · [Pose](#pose) · [Refinement](#refinement) · [2× results](#upscaling)

## Depth

**海螺小镇 → 雪夜岩岛**　观察塔楼的位置、左侧的弧线和右下角的帆船。参考图决定了大致轮廓，月亮的位置、屋顶和灯光仍随生成结果变化。

![The original shell town, its Depth Anything V2 map and a winter scene at 70% depth strength](depth.png)

I kept the prompt and seed fixed at `42006` for both winter scenes below. The text-only version has a central clock tower. With the depth map at **70%**, the tower moves to the right and the silhouette wraps around the village.

![Seed 42006 with depth control off and on at 70 percent](depth-ab.png)

## Pose

**同一个动作，两种风格**　我先用文生图生成红衣舞者，再让 DWPose 提取身体和手部关键点。下图能看到高举的手臂、弯曲的膝盖和向外伸展的腿。手指与脚尖仍会有偏差。

![Studio dancer, DWPose skeleton and neon illustration at 100 percent pose strength](pose.png)

The illustration uses seed `42008`. For the rooftop pair below I locked both runs to `42003` and used the same prompt. With pose control enabled, the dancer’s arm lifts above the head and the leg extends sideways.

![Rooftop dancer at seed 42003 with the same prompt, first without pose control, then with pose at 100 percent](pose-ab.png)

Both A/B pairs use **848 × 1232**, Euler sampling, the normal scheduler, six steps and CFG 1. I used Depth Anything V2 ViT-S for depth and DWPose at 640 px for pose, with face detection disabled.

## Refinement

**同一座灯塔，重绘幅度从 10% 调到 22%**　两张局部图的裁切位置一致。对照右侧的柏树、楼梯和蓝色屋顶，可以看到精修会改写建筑细节。

![Lighthouse and hillside homes at 10 and 22 percent denoise](refine.png)

For this run, I started from the same **832 × 1216** shell town, seed `42004`. I resized it to 125%, encoded it again and ran a four-step refinement pass at CFG 1. Both results are **1040 × 1520**.

**直接放大和先精修再放大**　下图比较相同视野。左图直接放大两倍，右图先按 125% 精修，再放大两倍。两条路线的最终像素数不同，适合观察细节变化。

![Matching views of the village after direct 2× upscaling and after 125 percent refinement followed by 2× upscaling](upscale.png)

The 4.2 workflow uses **2x-AnimeSharpV3**. Direct upscaling yields **1664 × 2432**. Refining at 10% denoise first yields **2080 × 3040** after upscaling.

## Upscaling

**4.3 本地实验**　我想知道加一点噪声，会让放大结果变化多少。下图列出了全部 16 种方案。混合方案取 50% 模型输出和 50% 双三次插值结果。

![RMS changes for 16 upscaling methods on four crops. The data are also available as a CSV.](noise-all.svg)

[View all 64 values as CSV](noise.csv)

I took four **160 × 160** crops from the rooftop dancer and winter island, then ran each method twice. The second input had added Gaussian noise (σ = 3/255, seed 413), shared across RGB channels. I enlarged both inputs to **320 × 320**, excluded a 32 px border on each side and measured the root mean square difference between the two outputs in grayscale levels (0–255).

**Lower values mean less change under this test.** Smoothing can also lower the score. In the face crop, mixing SwinIR with bicubic reduced the difference from **3.63 to 2.63**. On the sky crop the same blend increased it from **0.21 to 1.22**.

I ran 13 models with Spandrel 0.4.1 and tested two blends in ComfyUI, with bicubic as the baseline. The four crops are a small comparison set. I check the actual texture alongside these numbers before choosing a setting.

[Back to the profile](../../README.md) · [NO8D controls](https://github.com/no8d/ComfyUI-NO8D-controls)
