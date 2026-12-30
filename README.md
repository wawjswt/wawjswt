<picture>
  <source media="(max-width: 600px)" srcset="works/hero-mission-mobile.svg" />
  <img src="works/hero-mission.svg" width="100%" alt="Wentian Shen (@wawjswt) · Computer Vision and Spatial AI · Wuhan University" />
</picture>

<p align="center">
  <a href="#stable-diffusion-lab">SD Lab</a> ·
  <a href="#uav-inspection">UAV</a> ·
  <a href="#3d-scenes">3D</a> ·
  <a href="#projects">Projects</a> ·
  <a href="mailto:Wentian_Shen@whu.edu.cn">Email</a>
</p>

Hi, I’m **Wentian Shen** at **Wuhan University**. I build drone inspection systems, reconstruct scenes from imagery and develop image generation workflows in ComfyUI.

同一张深度图能把夏日海岛变成雪夜小镇吗？最近，我在 ComfyUI 里试着换掉季节、材质和光线，保留画面里的空间关系。

`Python` `PyTorch` `OpenCV` `ComfyUI` `Flask`

## Stable Diffusion lab

[**Civitai ↗**](https://civitai.red/models/3093027/moss-pro-or-comfyui-workflow-text-to-image-depth-pose-and-hi-res-refinement?modelVersionId=3538776) · [实验图册](works/moss/README.md) · [6 组提示词](works/moss/prompts.md)

**MOSS Pro 4.2** is my public ComfyUI workflow for **MOSS Image**. Its 87 nodes cover text-to-image generation, depth and pose control, a second sampling pass for refinement and optional 2× upscaling.

### From a summer shell to a winter island

<img src="works/moss/depth.png" width="100%" alt="Summer shell village, its grayscale Depth Anything V2 map, and the winter island generated at 70% depth strength" />

**海螺变成了雪岛，帆船还在右下角。** I used Depth Anything V2 to extract the shape of the shell. At 70% depth strength, the rocky arch follows its curve, and the tower and boat stay on the right. [Compare with text alone →](works/moss/README.md#depth)

### One pose, two styles

<img src="works/moss/pose.png" width="100%" alt="A red-clad studio dancer, the DWPose skeleton and a neon illustration following the same pose" />

I generated the studio dancer first, then used **DWPose** to guide the illustration. Look at the raised arm and bent knee. The hand and foot angles still vary, even with pose strength at 100%.

<details>
<summary><b>See the rooftop dancer with pose control off and on</b></summary>

<img src="works/moss/pose-ab.png" width="100%" alt="Matched rooftop images at seed 42003 showing how pose control changes the jump" />

I kept the prompt, seed `42003`, resolution and six sampling steps fixed. The pose map changes both the direction of the jump and the position of the raised arm.
</details>

### How much texture survives 2× upscaling?

<img src="works/moss/upscale.png" width="100%" alt="Shell town detail after direct 2× enlargement and after a four-step refinement pass followed by 2× enlargement" />

In **4.2**, the left image goes straight to AnimeSharp V3. On the right, I enlarged the base to 125% and refined it for four steps before upscaling. Compare the blue roof tiles and the staircase at the right edge.

For **4.3**, I’m testing a blend of model output and bicubic interpolation locally. I compared **13 models, two blends and a bicubic baseline** on four crops. The chart shows six of those settings.

<img src="works/moss/noise.svg" width="100%" alt="RMS change after adding noise to four inputs. Blending SwinIR with bicubic lowers the face score from 3.63 to 2.63 but raises the sky score from 0.21 to 1.22." />

**Reading the chart** · Smaller values mean the output changed less when I added a little noise. Each 50% row mixes equal parts model output and bicubic interpolation.

同样是把 SwinIR 的输出和双三次插值各混一半，人像区域的变化从 3.63 降到 2.63，天空却从 0.21 升到 1.22。平滑也能降低数值，选方案时我还会检查发丝、衣缝和雪地纹理。

[All 16 results and test settings →](works/moss/README.md#upscaling) · [Compare 10% and 22% denoise →](works/moss/README.md#refinement)

### ComfyUI contributions

Two of my changes have been merged into [**NO8D controls**](https://github.com/no8d/ComfyUI-NO8D-controls).

- [**#36 · Live preview and manual output**](https://github.com/no8d/ComfyUI-NO8D-controls/pull/36) lets you watch denoising and pass a selected result downstream without sampling it again.
- [**#37 · Keyboard focus**](https://github.com/no8d/ComfyUI-NO8D-controls/pull/37) keeps the prompt API and rule managers inside ComfyUI’s settings dialog so the fields accept keyboard input.

## UAV inspection

I tested **YOLOv5** on two aerial views with different challenges. In one, the cars blend into a dark road. In the other, a small flame fills only a fraction of the frame.

<picture>
  <source media="(max-width: 600px)" srcset="works/gallery/aerial-detection-mobile.svg" />
  <img src="works/gallery/aerial-detection.svg" width="100%" alt="YOLOv5 boxes around vehicles at night and a flame in an outdoor test" />
</picture>

[YOLOv5 Drone](https://github.com/wawjswt/Yolov5-Drone) · [Watch demo ↗](https://raw.githubusercontent.com/wawjswt/wawjswt/main/works/drone.gif)

### Smart Detection API

A parked car can be in the camera’s field of view and still be outside the inspection area. My local **Flask** prototype uses DJI telemetry and three rules to decide which detections warrant an alert.

<img src="works/inspection-loop.svg" width="100%" alt="Animated illustration of an active flight segment, a polygon filtering out a parked car and four valid frames triggering a snapshot" />

1. **When to look.** GPS activates detection at the start of each flight segment and stops it at the end.
2. **Where to look.** The center of the box must fall inside that segment’s polygon. This rule filters out the parked car.
3. **When to alert.** After **four consecutive frames** with a valid detection, the service saves a snapshot and can send an alert.

<details>
<summary><b>How video, telemetry and model inference fit together</b></summary>

<img src="works/now-smart-detection-api.svg" width="100%" alt="Video and GPS inputs pass through Flask, YOLOv5, spatial checks and event confirmation before delivery" />

I use Flask with Waitress to manage tasks. Each task pairs an RTSP stream, HTTP stream or local video with the latest position, attitude and altitude from DJI MQTT. Target classes can use different YOLOv5 models and confidence thresholds.

The service streams annotated frames over MJPEG. If the video drops, it retries with exponential backoff. When it runs out of retries, it marks the task as failed and releases the capture resources.

[Animated data flow](works/mission-dashboard.svg) · [System architecture](works/smart-detection-api.svg)
</details>

<details>
<summary><b>API routes and request fields</b></summary>

- `POST /detect` starts a task with the fields shown below.
- `GET /video_feed/<task_id>` streams annotated frames.
- `GET /api/telemetry` looks up flight data by `sn`.
- `GET /get_latest_snapshot` retrieves the latest confirmed image by `task_id`.
- `POST /stop_detect` stops a task and releases the video stream.
- `POST /reload_models` reloads the models while the service is running.

Example request with placeholder values

```text
POST /detect
  rtsp_url: <video source>
  drone_sn: <drone ID>
  detect_classes: <classes>
  segments:
    - start: <GPS waypoint>
      stop: <GPS waypoint>
      roi: <normalized vertices>
```
</details>

## 3D scenes

### What can one satellite image tell us?

I used [**ABot-Earth**](https://github.com/amap-cvlab/ABot-Earth-0.5) to generate two 3D scenes, each from a single satellite image. At the port, I could follow the same breakwater, shoreline and roads in both views. Finer imagery made individual containers and vehicles easier to pick out.

<picture>
  <source media="(max-width: 600px)" srcset="works/gallery/port-scenes-mobile.svg" />
  <img src="works/gallery/port-scenes.svg" width="100%" alt="The port in a satellite image and a generated 3D view, with a diagonal breakwater and the same curved shoreline" />
</picture>

**Which parts can I trust?** I can trace a roof’s outline back to the input image. The model has to infer the height, the walls and anything hidden behind the building, so I use these views for exploration only.

### Ponds and farmland

<picture>
  <source media="(max-width: 600px)" srcset="works/gallery/water-scenes-mobile.svg" />
  <img src="works/gallery/water-scenes.svg" width="100%" alt="Ponds and fields in a satellite image alongside the generated landscape viewed at an angle" />
</picture>

The pond outlines and the road cutting diagonally through the fields were useful landmarks for checking alignment. The oblique view also shows how much terrain and texture the model fills in.

<details>
<summary><b>How I checked alignment and terrain height</b></summary>

<img src="works/recent-work/recent-work-radar.svg" width="100%" alt="Workflow from satellite input to Gaussian inspection, horizontal alignment and terrain comparison" />

I checked the Gaussian scene against the original image in plan view. The major features lined up horizontally. I then aligned a terrain raster to the georeferenced image grid, masked invalid cells and compared two ways to place the scene vertically.

- **Terrain drape** puts each point on the terrain surface.
- **Terrain plus relative height** adds the model’s local height to the terrain elevation, preserving more of the scene’s relief.

The terrain gives a ground reference. The generated heights remain unverified.
</details>

### Exploring a scene from new angles

With [**VGGT**](https://github.com/facebookresearch/vggt), I look at how camera poses line up around a reconstructed point cloud. With [**Gaussian Splatting**](https://github.com/graphdeco-inria/gaussian-splatting), I can move the virtual camera and inspect the scene from a new viewpoint.

<picture>
  <source media="(max-width: 600px)" srcset="works/gallery/gaussian-scenes-mobile.svg" />
  <img src="works/gallery/gaussian-scenes.svg" width="100%" alt="Gaussian Splatting views of two miniature figures, a dog and a Witcher character" />
</picture>

[Watch the novel-view demo ↗](https://raw.githubusercontent.com/wawjswt/wawjswt/main/works/demo.gif)

<details>
<summary><b>Inspect the VGGT point cloud and camera poses</b></summary>

<img src="works/gallery/visual-geometry.svg" width="100%" alt="VGGT reconstruction of a tabletop with camera poses arranged around the point cloud" />
</details>

## Projects

| Repository | What you can try |
| --- | --- |
| [YoloTools](https://github.com/wawjswt/YoloTools) | Edit labels, remap classes in batches and convert between VOC and YOLO in a desktop app. |
| [Camera Calibration](https://github.com/wawjswt/Camera-Calibration) | Calibrate a camera using photos of a checkerboard. |
| [Dive into Deep Learning](https://github.com/wawjswt/DiveIntoDeepLearning) | Study deep learning with Chinese notes and PyTorch examples. |
| [Football League Simulator](https://github.com/wawjswt/Football-League-Simulator) | Run an eight-club season over 14 rounds and read AI-generated match reports. |
| [Dossier Red Moon](https://github.com/wawjswt/Dossier-Red-Moon) | Follow an anonymous tip through police files, CCTV stills and diary pages in a Chinese mystery. |

<details>
<summary><b>Research interests and tools</b></summary>

- **Image generation** · ComfyUI, MOSS Image, DWPose, depth control and 2× upscaling.
- **Aerial vision** · Python, PyTorch and OpenCV for detecting objects in drone footage.
- **Spatial computing** · Photogrammetry, camera calibration and 3D Gaussian Splatting for exploring scenes from multiple views.
- **Systems** · Flask, MQTT and video streaming for inspection tasks, with Docker, Linux and Git for development.

[Research overview](works/research-radar.svg) · [Project timeline](works/mission-timeline.svg)
</details>

[All repositories ↗](https://github.com/wawjswt?tab=repositories) · [Projects I’ve starred ↗](https://github.com/wawjswt?tab=stars)

## Beyond the lab

I enjoy photography, music, games and football. [Super League](https://github.com/wawjswt/Super-League) combines the last two. What would happen if ten teams, each playing a different style of football, faced each other over a season?

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wawjswt/wawjswt/output/github-contribution-grid-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/wawjswt/wawjswt/output/github-contribution-grid-snake.svg" alt="A snake tracing my GitHub contributions" width="100%" />
</picture>

<p align="center">
  <b>欢迎交流 ComfyUI、无人机巡检与三维重建，也欢迎聊聊足球。</b><br />
  <a href="mailto:Wentian_Shen@whu.edu.cn">Wentian_Shen@whu.edu.cn</a>
</p>
