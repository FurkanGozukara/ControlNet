<!-- SECOURSES:START -->
<div align="center">

# ControlNet for Stable Diffusion: Control Images With Pose, Depth and Edges

**The original ControlNet code by lllyasviel: a sketch, an edge map, a depth map or a human pose controls the layout of the image, and the prompt controls its content.**

<a href="https://www.patreon.com/posts/86307255"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers"></a>
<a href="https://furkangozukara.com/apps/automatic1111-sd-web-ui-1-click-installer-sdxl-controlnet-xformers/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=YJebdQ30UZQ"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This copy is made for SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers](https://www.patreon.com/posts/86307255)**
>
> Not a member, or have a question about the SECourses files? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [lllyasviel/ControlNet](https://github.com/lllyasviel/ControlNet)

ControlNet adds an extra condition to Stable Diffusion. An uploaded picture becomes edges, lines, a pose or a depth map, and the new image keeps that structure while the prompt decides the rest. This is the original project by lllyasviel, with one line from SECourses that links to our tutorial.

The first video below installs this repository on a Windows PC and tests its apps. For daily use, the SECourses Automatic1111 installer sets up the ControlNet extension and has an optional downloader for all ControlNet models.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=YJebdQ30UZQ"><img src="https://img.youtube.com/vi/YJebdQ30UZQ/maxresdefault.jpg" width="100%" alt="AI That Keeps Your Sketch&#x27;s Shape: ControlNet User Scribbles in Stable Diffusion, First Try (2023)"></a><br><a href="https://www.youtube.com/watch?v=YJebdQ30UZQ"><b>AI That Keeps Your Sketch&#x27;s Shape: ControlNet User Scribbles in Stable Diffusion, First Try (2023)</b></a><br><a href="https://furkangozukara.com/videos/transform-your-sketches-into-masterpieces-with-stable-diffusion/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=vhqqmkTBMlU"><img src="https://img.youtube.com/vi/vhqqmkTBMlU/maxresdefault.jpg" width="100%" alt="Turn Sketches Into Finished Art With ControlNet in Automatic1111: Full 2023 Stable Diffusion Guide"></a><br><a href="https://www.youtube.com/watch?v=vhqqmkTBMlU"><b>Turn Sketches Into Finished Art With ControlNet in Automatic1111: Full 2023 Stable Diffusion Guide</b></a><br><a href="https://furkangozukara.com/videos/sketches-into-epic-art-with-1-click-a-guide-to-stable-diffusion/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=3E5fhFQUVLo"><img src="https://img.youtube.com/vi/3E5fhFQUVLo/maxresdefault.jpg" width="100%" alt="Scannable QR Code Art, Object Removal and Outpainting: Stable Diffusion ControlNet 1.1 Guide (2023)"></a><br><a href="https://www.youtube.com/watch?v=3E5fhFQUVLo"><b>Scannable QR Code Art, Object Removal and Outpainting: Stable Diffusion ControlNet 1.1 Guide (2023)</b></a><br><a href="https://furkangozukara.com/videos/scannable-qr-code-art-object-removal-and-outpainting-stable-diffusion/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=8Qf4x3-DFf4"><img src="https://img.youtube.com/vi/8Qf4x3-DFf4/maxresdefault.jpg" width="100%" alt="No GPU? Run Automatic1111 and Every ControlNet Model on a Cheap RunPod Cloud GPU (2024)"></a><br><a href="https://www.youtube.com/watch?v=8Qf4x3-DFf4"><b>No GPU? Run Automatic1111 and Every ControlNet Model on a Cheap RunPod Cloud GPU (2024)</b></a><br><a href="https://furkangozukara.com/videos/no-gpu-run-automatic1111-and-every-controlnet-model-on-a-cheap-runpod/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=ot5GkaxHPzk"><img src="https://img.youtube.com/vi/ot5GkaxHPzk/maxresdefault.jpg" width="100%" alt="Generative Fill for Free in Stable Diffusion: Mask Part of a Photo and ControlNet Fills It (2023)"></a><br><a href="https://www.youtube.com/watch?v=ot5GkaxHPzk"><b>Generative Fill for Free in Stable Diffusion: Mask Part of a Photo and ControlNet Fills It (2023)</b></a><br><a href="https://furkangozukara.com/videos/stable-diffusion-now-has-the-photoshop-generative-fill-feature-with/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=C_mJI4U23nQ"><img src="https://img.youtube.com/vi/C_mJI4U23nQ/maxresdefault.jpg" width="100%" alt="Make Epic 3D Text Art From Plain Text With Stable Diffusion ControlNet (Free, 2023)"></a><br><a href="https://www.youtube.com/watch?v=C_mJI4U23nQ"><b>Make Epic 3D Text Art From Plain Text With Stable Diffusion ControlNet (Free, 2023)</b></a><br><a href="https://furkangozukara.com/videos/generate-text-arts-fantastic-logos-by-using-controlnet-stable/">Chapters, notes and transcript</a></td>
</tr>
</table>

<details><summary><b>More related videos (2)</b></summary>

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=tXaQAkOgezQ"><img src="https://img.youtube.com/vi/tXaQAkOgezQ/maxresdefault.jpg" width="100%" alt="Copy the Style of One Image Onto Another With Stable Diffusion: ControlNet Style Transfer (2023)"></a><br><a href="https://www.youtube.com/watch?v=tXaQAkOgezQ"><b>Copy the Style of One Image Onto Another With Stable Diffusion: ControlNet Style Transfer (2023)</b></a><br><a href="https://furkangozukara.com/videos/new-style-transfer-extension-controlnet-of-automatic1111-stable/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=iFRdrRyAQdQ"><img src="https://img.youtube.com/vi/iFRdrRyAQdQ/maxresdefault.jpg" width="100%" alt="Pose AI Characters the Way You Want: ControlNet OpenPose Editor for Stable Diffusion (2023)"></a><br><a href="https://www.youtube.com/watch?v=iFRdrRyAQdQ"><b>Pose AI Characters the Way You Want: ControlNet OpenPose Editor for Stable Diffusion (2023)</b></a><br><a href="https://furkangozukara.com/videos/fantastic-new-controlnet-openpose-editor-extension-image-mixing/">Chapters, notes and transcript</a></td>
</tr>
</table>

</details>

## 📖 Guides on furkangozukara.com

- [Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers](https://furkangozukara.com/apps/automatic1111-sd-web-ui-1-click-installer-sdxl-controlnet-xformers/): Automatic1111 SD Web UI 1-click installer V13 for Windows, RunPod and Massed Compute with ADetailer, ControlNet, Deforum and xFormers, tested on an RTX 5090.
- [Z-Image Turbo Tutorial: LoRA Training, ControlNet Union & Presets](https://furkangozukara.com/apps/z-image-turbo-tutorial-lora-training-controlnet-union-presets/): Z-Image Turbo step by step: generate with ready SwarmUI presets, add Fun ControlNet Union and train LoRAs with Ostris AI Toolkit on GPUs from 6 GB.
- [RunPod Storage Network Volume Tutorial With Automatic1111 & ControlNet](https://furkangozukara.com/apps/runpod-storage-network-volume-tutorial-with-automatic1111-controlnet/): RunPod Storage Network Volume tutorial: permanent storage you can mount on any GPU, plus the latest Automatic1111 with all ControlNet models and InstantID.
- [AI Image Generation and Editing Apps](https://furkangozukara.com/topics/ai-image/): Text-to-image and image editing apps and guides: Qwen Image, FLUX, HiDream, SANA, Forge, Automatic1111, InstantID, IC-Light, background removal and more.

## 🧩 Related SECourses apps and posts

- **[Stable Diffusion WebUI Forge NEO: 1-Click Installer for Windows & Cloud](https://www.patreon.com/posts/138694680)**: Forge NEO is the up-to-date, maintained Forge Web UI; the installer sets it up with Torch 2.13.0, CUDA 13 and precompiled xFormers and Flash Attention. ([guide](https://furkangozukara.com/apps/stable-diffusion-webui-forge-neo-1-click-installer-for-windows-cloud/))
- **[SwarmUI Auto Installer & Ultimate Image and Video Model Downloader](https://www.patreon.com/posts/114517862)**: SwarmUI auto installer with extensions plus a unified AI models downloader for SwarmUI, ComfyUI, Automatic1111 and Forge, with 105 ready SwarmUI presets. ([guide](https://furkangozukara.com/apps/swarmui-auto-installer-ultimate-image-and-video-model-downloader/))
- **[InstantID Gradio App: 1-Click Face Transfer With Xinsir ControlNet](https://www.patreon.com/posts/118469722)**: InstantID Gradio app transfers a face from one photo into new SDXL images with Xinsir ControlNet; block swap lowers 1280x1280 runs to 8.25 GB VRAM. ([guide](https://furkangozukara.com/apps/instantid-gradio-app-1-click-face-transfer-with-xinsir-controlnet/))

## ❓ Questions and answers

**What does ControlNet do in Stable Diffusion?**

It makes the new image follow the structure of a picture you give it, such as edges, a sketch, a depth map or a body pose, while the text prompt controls the content.

**How do I install ControlNet for Automatic1111?**

The [Automatic1111 installer on Patreon](https://www.patreon.com/posts/86307255) installs the ControlNet extension, and a second file downloads the ControlNet models.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# ControlNet

Official implementation of [Adding Conditional Control to Text-to-Image Diffusion Models](https://github.com/lllyasviel/ControlNet/raw/main/github_page/control.pdf).

ControlNet is a neural network structure to control diffusion models by adding extra conditions.

![img](github_page/he.png)

It copys the weights of neural network blocks into a "locked" copy and a "trainable" copy. 

The "trainable" one learns your condition. The "locked" one preserves your model. 

Thanks to this, training with small dataset of image pairs will not destroy the production-ready diffusion models.

The "zero convolution" is 1×1 convolution with both weight and bias initialized as zeros. 

Before training, all zero convolutions output zeros, and ControlNet will not cause any distortion.

No layer is trained from scratch. You are still fine-tuning. Your original model is safe. 

This allows training on small-scale or even personal devices.

This is also friendly to merge/replacement/offsetting of models/weights/blocks/layers.

### FAQ

**Q:** But wait, if the weight of a conv layer is zero, the gradient will also be zero, and the network will not learn anything. Why "zero convolution" works?

**A:** This is not true. [See an explanation here](docs/faq.md).

**Q:** How to use it

**A:** A very detailed tutorial that shows install, run and use : [Tutorial link](https://www.youtube.com/watch?v=YJebdQ30UZQ)

# Stable Diffusion + ControlNet

By repeating the above simple structure 14 times, we can control stable diffusion in this way:

![img](github_page/sd.png)

Note that the way we connect layers is computational efficient. The original SD encoder does not need to store gradients (the locked original SD Encoder Block 1234 and Middle). The required GPU memory is not much larger than original SD, although many layers are added. Great!

# Production-Ready Pretrained Models

First create a new conda environment

    conda env create -f environment.yaml
    conda activate control

All models and detectors can be downloaded from [our huggingface page](https://huggingface.co/lllyasviel/ControlNet). Make sure that SD models are put in "ControlNet/models" and detectors are put in "ControlNet/annotator/ckpts". Make sure that you download all necessary pretrained weights and detector models from that huggingface page, including HED edge detection model, Midas depth estimation model, Openpose, and so on. 

We provide 9 Gradio apps with these models.

All test images can be found at the folder "test_imgs".

### News

2023/02/12 - Now you can play with any community model by [Transferring the ControlNet](https://github.com/lllyasviel/ControlNet/discussions/12).

2023/02/11 - [Low VRAM mode](docs/low_vram.md) is added. Please use this mode if you are using 8GB GPU(s) or if you want larger batch size.

## ControlNet with Canny Edge

Stable Diffusion 1.5 + ControlNet (using simple Canny edge detection)

    python gradio_canny2image.py

The Gradio app also allows you to change the Canny edge thresholds. Just try it for more details.

Prompt: "bird"
![p](github_page/p1.png)

Prompt: "cute dog"
![p](github_page/p2.png)

## ControlNet with M-LSD Lines

Stable Diffusion 1.5 + ControlNet (using simple M-LSD straight line detection)

    python gradio_hough2image.py

The Gradio app also allows you to change the M-LSD thresholds. Just try it for more details.

Prompt: "room"
![p](github_page/p3.png)

Prompt: "building"
![p](github_page/p4.png)

## ControlNet with HED Boundary

Stable Diffusion 1.5 + ControlNet (using soft HED Boundary)

    python gradio_hed2image.py

The soft HED Boundary will preserve many details in input images, making this app suitable for recoloring and stylizing. Just try it for more details.

Prompt: "oil painting of handsome old man, masterpiece"
![p](github_page/p5.png)

Prompt: "Cyberpunk robot"
![p](github_page/p6.png)

## ControlNet with User Scribbles

Stable Diffusion 1.5 + ControlNet (using Scribbles)

    python gradio_scribble2image.py

Note that the UI is based on Gradio, and Gradio is somewhat difficult to customize. Right now you need to draw scribbles outside the UI (using your favorite drawing software, for example, MS Paint) and then import the scribble image to Gradio. 

Prompt: "turtle"
![p](github_page/p7.png)

Prompt: "hot air balloon"
![p](github_page/p8.png)

### Interactive Interface

We actually provide an interactive interface

    python gradio_scribble2image_interactive.py

However, because gradio is very [buggy](https://github.com/gradio-app/gradio/issues/3166) and difficult to customize, right now, user need to first set canvas width and heights and then click "Open drawing canvas" to get a drawing area. Please do not upload image to that drawing canvas. Also, the drawing area is very small; it should be bigger. But I failed to find out how to make it larger. Again, gradio is really buggy.

The below dog sketch is drawn by me. Perhaps we should draw a better dog for showcase.

Prompt: "dog in a room"
![p](github_page/p20.png)

## ControlNet with Fake Scribbles

Stable Diffusion 1.5 + ControlNet (using fake scribbles)

    python gradio_fake_scribble2image.py

Sometimes we are lazy, and we do not want to draw scribbles. This script use the exactly same scribble-based model but use a simple algorithm to synthesize scribbles from input images.

Prompt: "bag"
![p](github_page/p9.png)

Prompt: "shose" (Note that "shose" is a typo; it should be "shoes". But it still seems to work.)
![p](github_page/p10.png)

## ControlNet with Human Pose

Stable Diffusion 1.5 + ControlNet (using human pose)

    python gradio_pose2image.py

Apparently, this model deserves a better UI to directly manipulate pose skeleton. However, again, Gradio is somewhat difficult to customize. Right now you need to input an image and then the Openpose will detect the pose for you.

Prompt: "Chief in the kitchen"
![p](github_page/p11.png)

Prompt: "An astronaut on the moon"
![p](github_page/p12.png)

## ControlNet with Semantic Segmentation

Stable Diffusion 1.5 + ControlNet (using semantic segmentation)

    python gradio_seg2image.py

This model use ADE20K's segmentation protocol. Again, this model deserves a better UI to directly draw the segmentations. However, again, Gradio is somewhat difficult to customize. Right now you need to input an image and then a model called Uniformer will detect the segmentations for you. Just try it for more details.

Prompt: "House"
![p](github_page/p13.png)

Prompt: "River"
![p](github_page/p14.png)

## ControlNet with Depth

Stable Diffusion 1.5 + ControlNet (using depth map)

    python gradio_depth2image.py

Great! Now SD 1.5 also have a depth control. FINALLY. So many possibilities (considering SD1.5 has much more community models than SD2).

Note that different from Stability's model, the ControlNet receive the full 512×512 depth map, rather than 64×64 depth. Note that Stability's SD2 depth model use 64*64 depth maps. This means that the ControlNet will preserve more details in the depth map.

This is always a strength because if users do not want to preserve more details, they can simply use another SD to post-process an i2i. But if they want to preserve more details, ControlNet becomes their only choice. Again, SD2 uses 64×64 depth, we use 512×512.

Prompt: "Stormtrooper's lecture"
![p](github_page/p15.png)

## ControlNet with Normal Map

Stable Diffusion 1.5 + ControlNet (using normal map)

    python gradio_normal2image.py

This model use normal map. Rightnow in the APP, the normal is computed from the midas depth map and a user threshold (to determine how many area is background with identity normal face to viewer, tune the "Normal background threshold" in the gradio app to get a feeling).

Prompt: "Cute toy"
![p](github_page/p17.png)

Prompt: "Plaster statue of Abraham Lincoln"
![p](github_page/p18.png)

Compared to depth model, this model seems to be a bit better at preserving the geometry. This is intuitive: minor details are not salient in depth maps, but are salient in normal maps. Below is the depth result with same inputs. You can see that the hairstyle of the man in the input image is modified by depth model, but preserved by the normal model. 

Prompt: "Plaster statue of Abraham Lincoln"
![p](github_page/p19.png)

## ControlNet with Anime Line Drawing

We also trained a relatively simple ControlNet for anime line drawings. This tool may be useful for artistic creations. (Although the image details in the results is a bit modified, since it still diffuse latent images.)

This model is not available right now. We need to evaluate the potential risks before releasing this model. Nevertheless, you may be interested in [transferring the ControlNet to any community model](https://github.com/lllyasviel/ControlNet/discussions/12).

![p](github_page/p21.png)

# Annotate Your Own Data

We provide simple python scripts to process images.

[See a gradio example here](docs/annotator.md).

# Train with Your Own Data

Training a ControlNet is as easy as (or even easier than) training a simple pix2pix. 

[See the steps here](docs/train.md).

# Citation

    @misc{control2023,
    author = "Lvmin Zhang and Maneesh Agrawala",
    title = "Adding Conditional Control to Text-to-Image Diffusion Models",
    month = "Feb",
    year = "2022"
    }

[Download the paper here](https://github.com/lllyasviel/ControlNet/raw/main/github_page/control.pdf).
