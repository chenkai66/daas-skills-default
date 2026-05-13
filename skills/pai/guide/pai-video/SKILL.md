---
name: pai-video
description: |
  This guide covers step-by-step console operations for video and image processing tasks in Platform for AI (PAI) Media Processing, including filtering videos by aspect ratio, resolution, duration, motion, NSFW score, text ratio, watermark, similarity, and aesthetic quality; tagging video frames; generating video captions; training GAN, image classification, object detection, and video classification models; and generating images from GANs. All operations are performed via the Machine Learning Designer GUI using LVM and DLC components.
  Trigger: 控制台,console,操作,界面,管理台,页面,DLC,GAN,LVM,NSFW,Torch,aesthetic,aspect ratio,caption,configure,dashboard,dataset,duration,easycv,filter,image classification,image generation,image processing,mapper,motion,object detection,predict,resolution,similarity,tag,text ratio,train,video classification,video generation,video processing,watermark,图像分类,图像处理,图像生成,目标检测,视频分类,视频处理,视频生成
---

# Platform for AI (PAI) 媒体处理 (Media Processing) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 按宽高比过滤视频 (Filter Video by Aspect Ratio) | Machine Learning Designer > Components > LVM Data Processing (DLC) > LVM-Aspect-Ratio Filter (DLC) | Access to Machine Learning Designer, OSS directory with video data | Filters MP4 videos by width-to-height ratio to clean training data |
| 过滤视频动作 (Filter Video Motions) | Machine Learning Designer > Components > LVM-Motion Filter (DLC) | Access to Machine Learning Designer, OSS directory with video data | Filters videos based on motion score calculated via optical flow |
| 过滤不当内容视频 (Filter NSFW Videos) | Machine Learning Designer > Components > LVM-NSFW Filter (DLC) | Access to Machine Learning Designer, OSS directory with video data | Removes videos with NSFW score above a specified threshold |
| 按分辨率过滤视频 (Filter Video Resolution) | Machine Learning Designer > Components > LVM-Resolution Filter (DLC) | Access to Deep Learning Containers (DLC), OSS directory with video files | Filters videos outside specified width/height pixel ranges |
| 视频帧打标 (Tag Video Frames) | Machine Learning Designer > Components > LVM-Tag Mapper (DLC) | OSS bucket with MP4 videos, GPU instance available | Uses RAM algorithm to tag sampled video frames and save as JSONL |
| 按文本比例过滤视频 (Filter Video Text Ratio) | Machine Learning Designer > Components > LVM-Text-Ratio Filter (DLC) | Access to PAI platform, OSS directory with video data, GPU instance | Filters videos based on proportion of text area in frames |
| 按相似度过滤视频 (Filter Video by Similarity) | PAI > Designer > Add Component > LVM-Video-text similarity filter (DLC) | Access to PAI console, OSS storage, GPU instance | Filters videos based on similarity between video content and text |
| 过滤带水印视频 (Filter Watermarked Videos) | Machine Learning Designer > Components > LVM Data Processing (DLC) > LVM-Watermark Filter | Access to Machine Learning Designer, OSS storage, GPU instance | Identifies and removes videos with watermark probability above threshold |
| 过滤视频数据集 (Filter Video Dataset) | Machine Learning Designer > Components > LVM-Aesthetic Filter (DLC) or LVM-Tag Filter (DLC) | GPU instance selected, OSS directory with video files | Filters videos by aesthetic score or presence of specified visual tags |
| 生成视频字幕 (Generate Video Captions) | Machine Learning Designer > Pipeline Editor > Component Library > LVM-Caption-Frames Mapper (DLC) or LVM-Caption-Video Mapper (DLC) | Access to Machine Learning Designer, OSS directory with MP4 videos, GPU instance | Generates descriptive captions using BLIP or VideoBLIP models |
| 按时长过滤视频 (Filter Video Data by Duration) | Machine Learning Designer > Components > LVM-Duration Filter (DLC) | Access to Machine Learning Designer, OSS directory with video data | Filters videos outside a specified duration range in seconds |
| 过滤带水印图像 (Filter Images for Watermark) | Machine Learning Designer > Components > LVM-Image-Watermark Filter (DLC) | GPU instance selected, OSS directory or image metadata file | Scores images for watermark probability and filters out high-scoring ones |
| 从GAN模型生成图像 (Generate Images from GAN Model) | ML Designer > Pipelines > [Pipeline Name] > Components > Image Generation Predict | PAI pipeline, pre-trained GAN model in OSS, output path in same bucket | Generates new images using pre-trained DCGAN, WGAN-GP, LSGAN, GGAN, PGGAN, or StyleGAN |
| 训练GAN模型 (Train GAN Model) | Machine Learning Designer > Image Generation Component | OSS access, training images in OSS, optional pre-trained model | Trains GAN models using DCGAN, WGAN-GP, LSGAN, GGAN, PGGAN, or StyleGAN architectures |
| 训练图像分类器 (Train Image Classifier) | Machine Learning Designer > Components > Video Algorithm > Offline Training > Image Classification (Torch) | Activated OSS bucket in same region, Designer authorized to access OSS | Trains PyTorch-based image classifiers with backbones like ResNet, ViT, Swin-T |
| 训练目标检测模型 (Train Object Detection Model) | Designer > Components > Object detection (easycv) | Activated OSS, Machine Learning Studio authorized to access OSS | Trains EasyCV-based models using YOLOX, FCOS, YOLOv5, or YOLOv7 |
| 配置视频分类组件 (Configure Video Classification Component) | Console > PAI > Machine Learning Designer > Components > Video Algorithm > Offline Training | Active OSS instance, Machine Learning Studio authorized to access OSS | Configures 3D CNN (X3D) or transformer (Swin) models for video classification |

## 操作步骤

### 按宽高比过滤视频 (Filter Video by Aspect Ratio)

**Navigation**: Machine Learning Designer > Components > LVM Data Processing (DLC) > LVM-Aspect-Ratio Filter (DLC)

**Prerequisites**:
- Access to Machine Learning Designer
- OSS directory with video data
- Understanding of video metadata files

**Steps**:

1. Open the Machine Learning Designer console
   - Element: **Machine Learning Designer** (link) — top navigation bar

2. Navigate to the LVM Data Processing (DLC) section
   - Element: **LVM Data Processing (DLC)** (menu) — left-side component library

3. Select the LVM-Aspect-Ratio Filter (DLC) component
   - Element: **LVM-Aspect-Ratio Filter (DLC)** (panel) — component list

4. Configure the Video Data OSS Path parameter
   - Element: **Video Data OSS Path** (text_input) — Field settings tab
   - Notes: If no upstream component is connected, manually select the OSS directory.

5. Set the Output File OSS Path parameter
   - Element: **Output File OSS Path** (text_input) — Field settings tab
   - Notes: This parameter is required.

6. Set the Minimum Aspect Ratio (W/H) and Maximum Aspect Ratio (W/H) parameters
   - Element: **Minimum Aspect Ratio (W/H)** (text_input) — Parameter settings tab
   - Notes: Specify as a fraction, e.g., 9/21.

7. Configure execution settings like Number of Processes and Resource Group
   - Element: **Number of Processes** (number_input) — Execution tuning tab
   - Notes: Choose CPU or GPU instance type based on cost and performance requirements.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Video Data OSS Path | text_input | No | — | The OSS directory containing the video data, or the metadata file video_meta.jsonl. |
| Output File OSS Path | text_input | Yes | — | The OSS directory where filtering results are saved. |
| Output Filename | text_input | Yes | result.jsonl | The base filename for the output file. |
| Minimum Aspect Ratio (W/H) | text_input | Yes | 9/21 | The minimum aspect ratio to keep. Videos with W/H below this value are filtered out. |
| Maximum Aspect Ratio (W/H) | text_input | Yes | 21/9 | The maximum aspect ratio to keep. Videos with W/H above this value are filtered out. |
| Number of Processes | number_input | Yes | 4 | The number of parallel processes for filtering. |
| Public Resource Group | dropdown | No | CPU, GPU | Select a CPU or GPU instance type and a Virtual Private Cloud (VPC). |
| Dedicated resource group | text_input | No | — | Specify the number of vCPUs, memory, shared memory, and GPUs to use. |
| Maximum Running Duration (seconds) | number_input | No | — | The time limit for the component run. If the run exceeds this limit, the job is terminated. |

### 过滤视频动作 (Filter Video Motions)

**Navigation**: Machine Learning Designer > Components > LVM-Motion Filter (DLC)

**Prerequisites**:
- Access to Machine Learning Designer
- OSS directory with video data
- Video metadata file (video_meta.jsonl)

**Steps**:

1. Open Machine Learning Designer
   - Element: **Machine Learning Designer** (link) — top navigation panel

2. Navigate to the LVM-Motion Filter (DLC) component
   - Element: **LVM-Motion Filter (DLC)** (panel) — components library

3. Configure the Video Data OSS Path parameter
   - Element: **Video Data OSS Path** (text_input) — Field Settings tab
   - Notes: If no upstream component exists, manually select the OSS directory containing video data.

4. Set the Output File OSS Path parameter
   - Element: **Output File OSS Path** (text_input) — Field Settings tab
   - Notes: Specify the directory where filtering results will be stored.

5. Configure Minimum Motion Score and Maximum Motion Score parameters
   - Element: **Minimum Motion Score** (text_input) — Parameter Settings tab
   - Notes: Set the minimum and maximum motion scores for filtering.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Video Data OSS Path | text_input | No | No default value | If no upstream component exists the first time you run this component, you must manually select the OSS directory in which the video data is stored. When the component runs, the video metadata file video_meta.jsonl is generated in the upper-level directory of the directory specified by this parameter. |
| Output File OSS Path | text_input | Yes | No default value | The OSS directory in which the filtering results are stored. The results include the following files: {name}.jsonl, {name}_stats.jsonl, dj_run_yaml.yaml. |
| Output Filename | text_input | Yes | result.jsonl | The file name of the filtering results. |
| Minimum Motion Score | text_input | Yes | 0.25 | The minimum motion score. |
| Maximum Motion Score | text_input | Yes | 20 | The maximum motion score. |
| FPS Sampling Rate | text_input | Yes | 2 | The frame sample rate of optical flow. |
| Number of Processes | text_input | Yes | 4 | The number of processes. |
| Select Resource Group | dropdown | No | Public Resource Group, Dedicated resource group | The instance type (CPU or GPU) and virtual private cloud (VPC) that you want to use. We recommend that you use the CPU instance type to save costs. |
| Maximum Running Duration (seconds) | text_input | No | No default value | The maximum period of time for which the component can run. If the specified period of time is exceeded, the job is terminated. |

### 过滤不当内容视频 (Filter NSFW Videos)

**Navigation**: Machine Learning Designer > Components > LVM-NSFW Filter (DLC)

**Prerequisites**:
- Access to Machine Learning Designer
- OSS directory with video data
- Video metadata file (video_meta.jsonl) if needed

**Steps**:

1. Open the Machine Learning Designer interface
   - Element: **Machine Learning Designer** (link) — top navigation panel

2. Add the LVM-NSFW Filter (DLC) component to the workflow
   - Element: **LVM-NSFW Filter (DLC)** (panel) — components library

3. Configure the Video Data OSS Path parameter
   - Element: **Video Data OSS Path** (text_input) — Field Settings tab
   - Notes: If no upstream component exists, manually select the OSS directory containing video data.

4. Set the Output File OSS Path parameter
   - Element: **Output File OSS Path** (text_input) — Field Settings tab
   - Notes: Specify the directory where filtering results will be stored.

5. Configure the NSFW Score Threshold parameter
   - Element: **NSFW Score Threshold** (number_input) — Parameter Settings tab
   - Notes: Set the maximum NSFW score allowed for video data.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Video Data OSS Path | text_input | No | No default value | If no upstream component exists the first time you run this component, you must manually select the OSS directory in which the video data is stored. |
| Output File OSS Path | text_input | Yes | No default value | The OSS directory in which the filtering results are stored. |
| Output Filename | text_input | Yes | result.jsonl | The file name of the filtering results. |
| NSFW Score Threshold | number_input | Yes | 0.5 | The maximum NSFW score. |
| Number of Sampled Frames | number_input | Yes | 1 | The number of video frames that are sampled. |
| Number of Processes | number_input | Yes | 4 | The number of processes. |
| Select Resource Group | dropdown | No | Public Resource Group, Dedicated resource group | Choose between public or dedicated resource groups. |
| Maximum Running Duration (seconds) | number_input | No | No default value | The maximum period of time for which the component can run. |

### 按分辨率过滤视频 (Filter Video Resolution)

**Navigation**: Machine Learning Designer > Components > LVM-Resolution Filter (DLC)

**Prerequisites**:
- Access to Deep Learning Containers (DLC)
- OSS directory with video files or metadata file

**Steps**:

1. Open Machine Learning Designer
   - Element: **Machine Learning Designer** (link) — Console home page
   - Notes: Ensure you have the necessary permissions to access and configure components.

2. Add the LVM-Resolution Filter (DLC) component
   - Element: **LVM-Resolution Filter (DLC)** (panel) — Components library
   - Notes: Drag and drop the component into the workflow canvas.

3. Configure the Video Data OSS Path
   - Element: **Video Data OSS Path** (text_input) — Field Settings tab
   - Notes: Select the OSS directory containing your video files or a metadata file.

4. Set Output File OSS Path
   - Element: **Output File OSS Path** (text_input) — Field Settings tab
   - Notes: Specify the OSS directory where the filtered results will be saved.

5. Define resolution thresholds
   - Element: **Minimum Width** (number_input) — Parameter Settings tab
   - Notes: Set the minimum width in pixels for accepted videos.

6. Run the component
   - Element: **Run** (button) — Top toolbar
   - Notes: Click to execute the video filtering process.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Video Data OSS Path | text_input | No | None | The OSS directory containing your video files, or the path to a video_meta.jsonl metadata file. |
| Output File OSS Path | text_input | Yes | None | The OSS directory where the filtered results are saved. |
| Output Filename | text_input | Yes | result.jsonl | The filename for the output results file. |
| Minimum Width | number_input | Yes | 1 | The minimum video width in pixels. Videos narrower than this value are excluded. |
| Maximum Width | number_input | Yes | 2048 | The maximum video width in pixels. Videos wider than this value are excluded. |
| Minimum Height | number_input | Yes | 1 | The minimum video height in pixels. Videos shorter than this value are excluded. |
| Maximum Height | number_input | Yes | 2048 | The maximum video height in pixels. Videos taller than this value are excluded. |
| Number of Processes | number_input | Yes | 4 | The number of parallel processes for filtering. Increase this value to speed up processing on large datasets. |
| Select Resource Group | dropdown | No | Public Resource Group, Dedicated resource group | The instance type (CPU or GPU) and virtual private cloud (VPC) to use. |
| Maximum Running Duration (seconds) | number_input | No | None | The time limit for the component run. If the run exceeds this limit, the job is terminated. |

### 视频帧打标 (Tag Video Frames)

**Navigation**: Machine Learning Designer > Components > LVM-Tag Mapper (DLC)

**Prerequisites**:
- An OSS bucket containing MP4 video files or a video metadata file (video_meta.jsonl)
- Access to Machine Learning Designer in PAI
- A GPU instance type available in a public or dedicated resource group

**Steps**:

1. Configure the LVM-Tag Mapper (DLC) component parameters
   - Element: **LVM-Tag Mapper (DLC)** (menu) — Machine Learning Designer interface
   - Notes: Select the component from the palette and drag it onto the canvas.

2. Set the Video Data OSS Path parameter
   - Element: **Video Data OSS Path** (text_input) — Parameter configuration panel
   - Notes: Enter the OSS directory containing the video files or the video_meta.jsonl file from a previous run.

3. Set the Output File OSS Path parameter
   - Element: **Output File OSS Path** (text_input) — Parameter configuration panel
   - Notes: Specify the OSS directory where output files will be saved.

4. Set the Output Filename parameter
   - Element: **Output Filename** (text_input) — Parameter configuration panel
   - Notes: Enter the filename for the tag results file in JSONL format.

5. Configure the Number of sampled frames parameter
   - Element: **Number of sampled frames** (text_input) — Parameter configuration panel
   - Notes: Enter the number of frames to sample per video.

6. Configure the Number of processes parameter
   - Element: **Number of processes** (text_input) — Parameter configuration panel
   - Notes: Enter the number of parallel processes for tag computation.

7. Select a resource group
   - Element: **Public resource group** (radio) — Resource group selection panel
   - Notes: Choose between Public resource group and Dedicated resource group based on your requirements.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Video Data OSS Path | text_input | No | None | The OSS directory containing the video files, or the video_meta.jsonl file from a previous run. Required if no upstream component is connected on the first run. |
| Output File OSS Path | text_input | Yes | None | The OSS directory where output files are saved. |
| Output Filename | text_input | Yes | result.jsonl | The filename for the tag results file. The file is saved in JSONL format. |
| Number of sampled frames | number_input | Yes | 3 | The number of frames sampled per video. Frames are selected at evenly spaced intervals based on video duration. |
| Number of processes | number_input | Yes | 4 | The number of parallel processes for tag computation. |
| Public resource group | radio | No | Public resource group, Dedicated resource group | Select the GPU instance type and VPC. Must be a GPU instance type. |
| Dedicated resource group | radio | No | Public resource group, Dedicated resource group | Specify the number of vCPUs, memory, shared memory, and GPUs. |
| Maximum running duration (seconds) | number_input | No | None | The maximum time the component is allowed to run. The job is terminated if this limit is exceeded. |

### 按文本比例过滤视频 (Filter Video Text Ratio)

**Navigation**: Machine Learning Designer > Components > LVM-Text-Ratio Filter (DLC)

**Prerequisites**:
- Access to the PAI platform
- OSS directory with video data
- GPU instance type configured

**Steps**:

1. Open the Machine Learning Designer
   - Element: **Machine Learning Designer** (link) — top navigation panel

2. Select the LVM-Text-Ratio Filter (DLC) component
   - Element: **LVM-Text-Ratio Filter (DLC)** (panel) — components library

3. Configure the Video Data OSS Path parameter
   - Element: **Video Data OSS Path** (text_input) — Field Settings tab
   - Notes: If no upstream component exists, manually select the OSS directory containing the video data.

4. Set the Output File OSS Path parameter
   - Element: **Output File OSS Path** (text_input) — Field Settings tab
   - Notes: Specify the directory where the filtering results will be stored.

5. Configure the Output Filename parameter
   - Element: **Output Filename** (text_input) — Field Settings tab
   - Notes: Specify the name of the output file.

6. Set the Minimum Text Area Ratio parameter
   - Element: **Minimum Text Area Ratio** (number_input) — Parameter Settings tab
   - Notes: Define the minimum ratio of the text area in video frames.

7. Set the Maximum Text Area Ratio parameter
   - Element: **Maximum Text Area Ratio** (number_input) — Parameter Settings tab
   - Notes: Define the maximum ratio of the text area in video frames.

8. Configure the Number of Sampled Frames parameter
   - Element: **Number of Sampled Frames** (number_input) — Parameter Settings tab
   - Notes: Specify the number of video frames to sample for analysis.

9. Set the Number of Processes parameter
   - Element: **Number of Processes** (number_input) — Execution Tuning tab
   - Notes: Define the number of processes to use for execution.

10. Select the resource group
    - Element: **Select Resource Group** (dropdown) — Execution Tuning tab
    - Notes: Choose between Public Resource Group or Dedicated Resource Group.

11. Configure the Maximum Running Duration parameter
    - Element: **Maximum Running Duration (seconds)** (number_input) — Execution Tuning tab
    - Notes: Set the maximum time the component can run before being terminated.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Video Data OSS Path | text_input | No | No default value | If no upstream component exists the first time you run this component, you must manually select the OSS directory in which the video data is stored. When the component runs, the video metadata file video_meta.jsonl is generated in the upper-level directory of the directory specified by this parameter. When you use the component to process the video data later, you can directly select the file video_meta.jsonl. |
| Output File OSS Path | text_input | Yes | No default value | The OSS directory in which the filtering results are stored. The results include the following files: {name}.jsonl: the output file. You can configure the Output Filename parameter to specify the output file. {name}_stats.jsonl: the state file. dj_run_yaml.yaml: the parameter configuration file used when the algorithm runs. |
| Output Filename | text_input | Yes | result.jsonl | The file name of the filtering results. |
| Minimum Text Area Ratio | number_input | Yes | 0 | The minimum ratio of the text area. |
| Maximum Text Area Ratio | number_input | Yes | 1 | The maximum ratio of the text area. |
| Number of Sampled Frames | number_input | Yes | 1 | The number of video frames that are sampled. The system evenly collects frames in a video for analysis based on the video duration. |
| Number of Processes | number_input | Yes | 4 | The number of processes. |
| Select Resource Group | dropdown | No | Public Resource Group, Dedicated resource group | The instance type (CPU or GPU) and virtual private cloud (VPC) that you want to use. You must select the GPU instance type for the algorithm. |
| Maximum Running Duration (seconds) | number_input | No | No default value | The maximum period of time for which the component can run. If the specified period of time is exceeded, the job is terminated. |

### 按相似度过滤视频 (Filter Video by Similarity)

**Navigation**: PAI > Designer > Add Component > LVM-Video-text similarity filter (DLC)

**Prerequisites**:
- Access to PAI console
- OSS storage access
- GPU-accelerated instance available

**Steps**:

1. Add the component to the workflow
   - Element: **LVM-Video-text similarity filter (DLC)** (button) — Components panel
   - Notes: Ensure the component is available in the Designer workflow.

2. Configure the Video Data OSS Path parameter
   - Element: **Video Data OSS Path** (text_input) — Right-side configuration pane
   - Notes: Specify the OSS path of the training data file.

3. Set the Output File Name parameter
   - Element: **Output File Name** (text_input) — Right-side configuration pane
   - Notes: Enter the desired name for the filtering result file.

4. Configure the Minimum Text-Image Similarity parameter
   - Element: **Minimum Text-Image Similarity** (number_input) — Right-side configuration pane
   - Notes: Set the minimum similarity score to keep.

5. Select a resource group
   - Element: **Select resource group** (dropdown) — Right-side configuration pane
   - Notes: Choose either Public resource group or Dedicated resource group.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Video Data OSS Path | text_input | No | None | The training data file. For more information, see Algorithm description. |
| OSS Path for Output File | text_input | Yes | None | The storage folder for the filtering results. |
| Output File Name | text_input | Yes | result.jsonl | The name of the filtering result file. |
| Minimum Text-Image Similarity | number_input | Yes | 0.1 | The minimum text-image similarity score to keep. |
| Maximum Text-Image Similarity | number_input | Yes | 1 | The maximum text-image similarity score to keep. |
| Number of Sampled Frames | number_input | Yes | 3 | The number of video frames to sample. |
| Select resource group | dropdown | No | Public resource group, Dedicated resource group | Select node specifications, such as CPU or GPU instance types, and a virtual private cloud (VPC). |
| Maximum Runtime | text_input | No | None | The maximum runtime of the component. The job stops if the runtime exceeds this value. |

### 过滤带水印视频 (Filter Watermarked Videos)

**Navigation**: Machine Learning Designer > Components > LVM Data Processing (DLC) > LVM-Watermark Filter

**Prerequisites**:
- Access to Machine Learning Designer
- OSS storage access
- GPU instance type available in resource group

**Steps**:

1. Select the LVM-Watermark Filter component
   - Element: **LVM-Watermark Filter** (menu) — Components library in Machine Learning Designer

2. Connect an upstream component
   - Element: **Read File Data** (button) — Input section of the component
   - Notes: Choose either 'Read File Data' or another component from 'LVM Data Processing (DLC)'

3. Configure the Video Data OSS Path
   - Element: **Video Data OSS Path** (text_input) — Field settings section
   - Notes: Set this parameter manually if no upstream component is connected

4. Set the Output File OSS Path
   - Element: **Output File OSS Path** (text_input) — Field settings section
   - Notes: This parameter is required and must point to an OSS directory

5. Configure the Output Filename
   - Element: **Output Filename** (text_input) — Field settings section
   - Notes: The default filename is 'result.jsonl'

6. Set the Watermark Probability threshold
   - Element: **Watermark Probability** (text_input) — Parameter settings section
   - Notes: The default value is 0.8

7. Configure the Number of Sampled Frames
   - Element: **Number of Sampled Frames** (text_input) — Parameter settings section
   - Notes: The default value is 1

8. Set the Number of Processes
   - Element: **Number of Processes** (text_input) — Execution tuning section
   - Notes: The default value is 4

9. Select a GPU instance type
   - Element: **Public Resource Group** (dropdown) — Resource group section
   - Notes: A GPU instance is required for watermark detection

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Video Data OSS Path | text_input | No | — | The OSS directory containing the video files. |
| Output File OSS Path | text_input | Yes | — | The OSS directory where filtering results are written. |
| Output Filename | text_input | Yes | result.jsonl | The base filename for the output and statistics files. |
| Watermark Probability | number_input | Yes | 0.8 | The maximum watermark probability. Videos whose watermark probability exceeds this threshold are filtered out. |
| Number of Sampled Frames | number_input | Yes | 1 | The number of frames sampled from each video for analysis. |
| Number of Processes | number_input | Yes | 4 | The number of parallel processes used during filtering. |
| Public Resource Group | dropdown | No | — | The instance type (CPU or GPU) and virtual private cloud (VPC) to use. |
| Dedicated resource group | text_input | No | — | The number of vCPUs, memory, shared memory, and GPUs to allocate. |
| Maximum Running Duration (seconds) | number_input | No | — | The maximum time the component can run. If this limit is exceeded, the job is terminated. |

### 过滤视频数据集 (Filter Video Dataset)

**Navigation**: Machine Learning Designer > Components > LVM-Aesthetic Filter (DLC) or LVM-Tag Filter (DLC)

**Prerequisites**:
- GPU instance type selected
- OSS directory with video files available

**Steps**:

1. Configure the component parameters
   - Element: **Video Data OSS Path** (text_input) — Parameter settings section
   - Notes: On first run, specify the OSS directory containing the video data. On subsequent runs, point to the video_meta.jsonl file directly.

2. Set the output OSS path
   - Element: **Output File OSS Path** (text_input) — Parameter settings section
   - Notes: Specify the OSS directory where filtering results will be stored.

3. Set the output filename
   - Element: **Output Filename** (text_input) — Parameter settings section
   - Notes: Enter the base name for the output file (default: result.jsonl).

4. Configure aesthetic score thresholds
   - Element: **Minimum Aesthetic Score** (text_input) — Parameter settings section
   - Notes: Set the minimum aesthetic score threshold for video filtering.

5. Configure aesthetic score thresholds
   - Element: **Maximum Aesthetic Score** (text_input) — Parameter settings section
   - Notes: Set the maximum aesthetic score threshold for video filtering.

6. Set the number of sampled frames
   - Element: **Number of Sampled Frames** (text_input) — Parameter settings section
   - Notes: Specify the number of frames to sample per video for aesthetic scoring.

7. Set the number of parallel processes
   - Element: **Number of Processes** (text_input) — Execution tuning section
   - Notes: Configure the number of parallel worker processes for execution.

8. Select resource group
   - Element: **Public Resource Group** (checkbox) — Select resource group section
   - Notes: Choose the GPU instance type for the algorithm.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Video Data OSS Path | text_input | No | — | The OSS directory containing the video data. On the first run without an upstream component, specify this directory manually. |
| Output File OSS Path | text_input | Yes | — | The OSS directory where filtering results are stored. |
| Output Filename | text_input | Yes | result.jsonl | The base file name for the output file. |
| Minimum Aesthetic Score | number_input | Yes | 0.3 | Videos with a mean aesthetic score below this threshold are filtered out. |
| Maximum Aesthetic Score | number_input | Yes | 1 | Videos with a mean aesthetic score above this threshold are filtered out. |
| Number of Sampled Frames | number_input | Yes | 3 | The number of frames sampled per video. Frames are drawn at equal intervals across the video duration. |
| Number of Processes | number_input | Yes | 4 | The number of parallel worker processes. |
| Tag List | text_input | Yes | person, animal | Comma-separated list of content tags to filter for. |
| Public resource group | dropdown | No | — | The GPU instance type and VPC to use. You must select the GPU instance type for the algorithm. |

### 生成视频字幕 (Generate Video Captions)

**Navigation**: Machine Learning Designer > Pipeline Editor > Component Library > LVM-Caption-Frames Mapper (DLC) or LVM-Caption-Video Mapper (DLC)

**Prerequisites**:
- Access to Machine Learning Designer
- OSS directory with MP4 video data
- GPU instance type configured

**Steps**:

1. Open the Machine Learning Designer console
   - Element: **Machine Learning Designer** (link) — top navigation bar

2. Navigate to the Pipeline Editor
   - Element: **Pipeline Editor** (menu) — left navigation panel

3. Add the LVM-Caption-Frames Mapper (DLC) component to the canvas
   - Element: **LVM-Caption-Frames Mapper (DLC)** (panel) — component library

4. Configure the Video Data OSS Path parameter
   - Element: **Video Data OSS Path** (text_input) — Field Settings tab
   - Notes: Specify the OSS directory containing your video data

5. Configure the Output File OSS Path parameter
   - Element: **Output File OSS Path** (text_input) — Field Settings tab
   - Notes: Specify the OSS directory where output files will be saved

6. Set the Output Filename parameter
   - Element: **Output Filename** (text_input) — Field Settings tab
   - Notes: Enter the desired filename for the caption output file

7. Configure the Number of Candidate Captions parameter
   - Element: **Number of Candidate Captions** (number_input) — Parameter Settings tab
   - Notes: Set the number of caption candidates generated per frame

8. Configure the Number of Sampled Frames parameter
   - Element: **Number of Sampled Frames** (number_input) — Parameter Settings tab
   - Notes: Set the number of frames sampled from each video

9. Select a GPU instance type for resource group
   - Element: **Select Resource Group - Public Resource Group** (dropdown) — Execution Tuning tab
   - Notes: Choose a GPU instance type for optimal performance

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Video Data OSS Path | text_input | No | - | The OSS directory containing your video data. |
| Output File OSS Path | text_input | Yes | - | The OSS directory where output files are saved. |
| Output Filename | text_input | Yes | result.jsonl | The file name of the caption output file. |
| Number of Candidate Captions | number_input | Yes | 1 | The number of caption candidates generated per frame. |
| Number of Sampled Frames | number_input | Yes | 3 | The number of frames sampled from each video. |
| Select Resource Group - Public Resource Group | dropdown | No | Public Resource Group | The instance type (CPU or GPU) and virtual private cloud (VPC) to use. Select a GPU instance type. |
| Select Resource Group - Dedicated resource group | dropdown | No | Dedicated resource group | The number of vCPUs, memory, shared memory, and GPUs to allocate. |
| Maximum Running Duration (seconds) | number_input | No | - | The maximum time the component is allowed to run. If this limit is exceeded, the job is terminated. |

### 按时长过滤视频 (Filter Video Data by Duration)

**Navigation**: Machine Learning Designer > Components > LVM-Duration Filter (DLC)

**Prerequisites**:
- Access to Machine Learning Designer
- OSS directory with video data
- Basic understanding of video processing workflows

**Steps**:

1. Open the Machine Learning Designer interface
   - Element: **Machine Learning Designer** (link) — top navigation bar
   - Notes: Ensure you have the necessary permissions to access and configure components.

2. Locate and select the LVM-Duration Filter (DLC) component
   - Element: **LVM-Duration Filter (DLC)** (panel) — components library
   - Notes: This component is typically found in the 'Data Processing' section.

3. Configure the Video Data OSS Path parameter
   - Element: **Video Data OSS Path** (text_input) — parameter settings panel
   - Notes: If no upstream component is connected, this parameter is required on the first run.

4. Set the Output File OSS Path parameter
   - Element: **Output File OSS Path** (text_input) — parameter settings panel
   - Notes: This parameter is required and specifies where the filtered results will be stored.

5. Specify the Output Filename parameter
   - Element: **Output Filename** (text_input) — parameter settings panel
   - Notes: This sets the name of the filtered output file.

6. Set the Minimum Duration Time (s) parameter
   - Element: **Minimum Duration Time (s)** (text_input) — parameter settings panel
   - Notes: This defines the minimum video duration to retain.

7. Set the Maximum Duration Time (s) parameter
   - Element: **Maximum Duration Time (s)** (text_input) — parameter settings panel
   - Notes: This defines the maximum video duration to retain.

8. Adjust the Number of Processes parameter for execution tuning
   - Element: **Number of Processes** (text_input) — execution tuning section
   - Notes: This controls the number of parallel processes used during filtering.

9. Select a resource group for execution
   - Element: **Public Resource Group** (dropdown) — resource group selection section
   - Notes: Choose between public and dedicated resource groups based on your requirements.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Video Data OSS Path | text_input | No | — | The OSS directory containing video data, or the video_meta.jsonl metadata file. Required on the first run when no upstream component is connected. |
| Output File OSS Path | text_input | Yes | — | The OSS directory where filtering results are stored. |
| Output Filename | text_input | Yes | result.jsonl | The filename for the filtered output file (the {name}.jsonl output). |
| Minimum Duration Time (s) | text_input | Yes | 0 | The minimum video duration to keep, in seconds. Videos shorter than this value are excluded. |
| Maximum Duration Time (s) | text_input | Yes | 60 | The maximum video duration to keep, in seconds. Videos longer than this value are excluded. |
| Number of Processes | text_input | Yes | 4 | The number of parallel processes to use during filtering. |
| Public Resource Group | dropdown | No | — | The instance type (CPU or GPU) and virtual private cloud (VPC) to use. Use the CPU instance type to save costs. |
| Dedicated resource group | dropdown | No | — | The number of vCPUs, memory, shared memory, and GPUs to allocate. |
| Maximum Running Duration (seconds) | text_input | No | — | The time limit for the component run. If exceeded, the job is terminated. |

### 过滤带水印图像 (Filter Images for Watermark)

**Navigation**: Machine Learning Designer > Components > LVM-Image-Watermark Filter (DLC)

**Prerequisites**:
- A GPU instance type must be selected for the resource group
- An OSS directory or image metadata file must be provided as input

**Steps**:

1. Configure the component in Machine Learning Designer
   - Element: **LVM-Image-Watermark Filter (DLC)** (panel) — Machine Learning Designer interface
   - Notes: Ensure a GPU instance type is selected for the resource group.

2. Set the Image Data OSS Path parameter
   - Element: **Image Data OSS Path** (text_input) — Field Settings tab
   - Notes: Specify an OSS directory or image metadata file. If no upstream component is connected, select the OSS directory manually.

3. Set the Output File OSS Path parameter
   - Element: **Output File OSS Path** (text_input) — Field Settings tab
   - Notes: Choose the OSS directory where filtering results will be stored.

4. Set the Output Filename parameter
   - Element: **Output Filename** (text_input) — Field Settings tab
   - Notes: Enter the filename for the filtered dataset (e.g., result.jsonl).

5. Set the Watermark Probability threshold
   - Element: **Watermark Probability** (text_input) — Parameter Settings tab
   - Notes: Define the maximum watermark probability. Images above this value will be filtered out.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Image Data OSS Path | text_input | No | — | The OSS directory where image data is stored, or an image metadata file. |
| Output File OSS Path | text_input | Yes | — | The OSS directory where filtering results are stored. |
| Output Filename | text_input | Yes | result.jsonl | The filename for the filtered dataset. |
| Watermark Probability | number_input | Yes | 0.8 | The maximum watermark probability. Images with a score above this value are filtered out. |
| Select Resource Group — Public Resource Group | dropdown | No | — | The instance type (CPU or GPU) and virtual private cloud (VPC) to use. You must select a GPU instance type for the algorithm. |
| Select Resource Group — Dedicated resource group | dropdown | No | — | The number of vCPUs, memory, shared memory, and GPUs to allocate. |
| Maximum Running Duration (seconds) | number_input | No | — | The maximum time the component can run. The job is terminated if this limit is exceeded. |

### 从GAN模型生成图像 (Generate Images from GAN Model)

**Navigation**: ML Designer > Pipelines > [Pipeline Name] > Components > Image Generation Predict

**Prerequisites**:
- A PAI Machine Learning Designer pipeline
- A pre-trained GAN model file accessible from an OSS path
- An OSS output path in the same bucket as the pre-trained model

**Steps**:

1. Add the component to the pipeline
   - Element: **image generation predict** (button) — Component library
   - Notes: Drag and drop the component onto the canvas.

2. Connect the model input
   - Element: **Read File Data** (panel) — Input port
   - Notes: Connect an upstream Read File Data or Image Generation component to the input port.

3. Set the output path
   - Element: **oss path for output dir** (text_input) — Fields Setting tab
   - Notes: Enter the OSS path where generated images will be saved.

4. Select GPU instance type
   - Element: **Tuning** (tab) — Component settings
   - Notes: Select a GPU instance type for the algorithm.

5. Run the pipeline
   - Element: **Run** (button) — Top toolbar
   - Notes: Click Run to execute the pipeline and generate images.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| oss path for model | text_input | No | None | OSS path where the model file resides. Required only when no upstream Read File Data or Image Generation component is connected. |
| oss path for output dir | text_input | Yes | None | OSS path where generated images are saved. Must be in the same OSS bucket as the pre-trained model. |
| model type | dropdown | Yes | DCGAN, WGAN-GP, LSGAN, GGAN, PGGGAN, StyleGAN | GAN architecture to use for image generation. |
| num samples | number_input | Yes | 16 | Total number of samples to be generated. |
| number batches | number_input | Yes | 4 | Number of samples to be generated in each batch. |
| Select Resource Group > Public Resource Group | dropdown | No | None | Instance type and virtual private cloud (VPC) for the component. Select a GPU instance type. |
| Dedicated resource group | text_input | No | None | Number of CPU cores, memory, shared memory, and GPUs for the component when using a dedicated resource group. |
| Maximum Running Duration (seconds) | number_input | No | None | Time limit for the component run. If exceeded, the job is terminated. |

### 训练GAN模型 (Train GAN Model)

**Navigation**: Machine Learning Designer > Image Generation Component

**Prerequisites**:
- Access to Object Storage Service (OSS)
- Training images stored in OSS
- Pre-trained model (optional) stored in same OSS bucket as training images

**Steps**:

1. Add the image generation component to your pipeline
   - Element: **image generation** (button) — Machine Learning Designer interface

2. Configure the oss path to train data parameter
   - Element: **oss path to train data** (text_input) — Fields Setting tab
   - Notes: If not connecting an upstream data source

3. Configure the oss path to output distributed parameter
   - Element: **oss path to output distributed** (text_input) — Fields Setting tab
   - Notes: The output path must be in the same OSS bucket as your training images

4. Select the desired GAN architecture
   - Element: **image generation network** (text_input) — Parameters Setting tab
   - Notes: Available options: DCGAN, WGAN-GP, LSGAN, GGAN, PGGAN, and StyleGAN

5. Configure training parameters
   - Element: **learning rate** (text_input) — Parameters Setting tab
   - Notes: Set the learning rate for model optimization

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| oss path to train data | text_input | No | None | If you do not connect an upstream data source, manually specify the OSS path where training images are stored. |
| oss path to pretrained model | text_input | No | None | The OSS path to a pre-trained model for transfer learning. If left empty, training starts from scratch. The pre-trained model must be stored in the same OSS bucket as your training images. |
| oss path to output distributed | text_input | Yes | None | The OSS path where the trained model will be saved. The output path must be in the same OSS bucket as your training images. |
| image generation network | dropdown | Yes | DCGAN, WGAN-GP, LSGAN, GGAN, PGGAN, StyleGAN | The GAN architecture to use for training. |
| learning rate | number_input | Yes | 0.001 | The learning rate for model optimization. |
| number of train iterations | number_input | Yes | 10000 | The total number of training iterations. Each iteration processes one batch of images (determined by the batch size parameter). |
| visualization iterations | number_input | Yes | 1000 | The interval at which the model generates sample images from random noise for visual inspection. |
| batch size | number_input | Yes | 32 | The number of images processed in each training iteration. |
| model save interval | number_input | No | 1 | The frequency at which model checkpoints are saved during training (measured in epochs). |
| Select Resource Group | dropdown | No | Public Resource Group, Dedicated resource group | Select the instance type and VPC for training. A GPU instance type is required for this algorithm. |
| Maximum Running Duration (seconds) | number_input | No | None | The maximum execution time for the component. Training terminates if this duration is exceeded. |

### 训练图像分类器 (Train Image Classifier)

**Navigation**: Machine Learning Designer > Components > Video Algorithm > Offline Training > Image Classification (Torch)

**Prerequisites**:
- An activated OSS bucket in the same region as your Designer workspace
- Machine Learning Designer authorized to access OSS

**Steps**:

1. Add the image classification (Torch) component to your pipeline
   - Element: **Video Algorithm** (menu) — Component library

2. Connect upstream 'Read OSS data' components to the input ports
   - Element: **Data annotation path for training** (text_input) — Input ports section
   - Notes: If you connect data through an input port and also set the corresponding annotation path parameter, the input port value takes precedence.

3. Configure parameters in the Fields Setting tab
   - Element: **oss dir to save model** (text_input) — Fields Setting tab
   - Notes: Example: oss://examplebucket/yunji.cjy/designer_test

4. Set the 'Data Source Type' parameter
   - Element: **Data Source Type** (dropdown) — Fields Setting tab
   - Notes: Valid values: ClsSourceImageList, ClsSourceItag

5. Configure training parameters in the Parameters Setting tab
   - Element: **backbone** (dropdown) — Parameters Setting tab
   - Notes: Choose based on your dataset size, accuracy requirements, and available compute

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| model type | dropdown | Yes | classification | The classification task type. Only 'classification' is supported. |
| oss dir to save model | text_input | Yes |  | The OSS directory where the trained model is saved. |
| oss annotation path for training data | text_input | No |  | OSS path of the labeled training annotation file. |
| oss annotation path for evaluation data | text_input | No |  | OSS path of the labeled evaluation annotation file. |
| class list file | text_input | Yes |  | Specifies image category names. Accepts three formats: a bracket-delimited list, an OSS path to a TXT file, or leave blank to use numeric labels. |
| Data Source Type | dropdown | Yes | ClsSourceImageList, ClsSourceItag | The annotation format of your input data. |
| oss path for pretrained model | text_input | No |  | OSS path of a custom pre-trained model. |
| backbone | dropdown | Yes | resnet, resnext, hrnet, vit, swint, mobilenetv2, inceptionv4 | The backbone architecture for feature extraction. |
| num classes | number_input | Yes |  | The number of image categories in your dataset. |
| image size after resizing | number_input | Yes | 224 | The pixel dimension to which images are resized (square). |
| optimizer | dropdown | Yes | SGD, Adam | The optimization algorithm. |
| initial learning rate | number_input | Yes | 0.05 | The starting learning rate. |
| learning rate policy | dropdown | Yes | step | The strategy for adjusting the learning rate during training. |
| lr step | text_input | Yes | [30,60,90] | The epoch numbers at which the learning rate decays by 90%. |
| train batch size | number_input | Yes | 2 | Number of samples per training iteration. |
| eval batch size | number_input | Yes | 2 | Number of samples per evaluation iteration. |
| total train epochs | number_input | Yes | 1 | Total number of training passes over the full dataset. |
| save checkpoint epoch | number_input | No | 1 | Interval (in epochs) at which a checkpoint is saved. |
| Exported model type | dropdown | Yes | raw, ONNX | Format of the exported model. |
| number process of reading data per gpu | number_input | No | 4 | Number of data-loading threads per GPU. |
| use fp 16 | checkbox | No |  | Enables FP16 (half-precision) training to reduce GPU memory usage. |
| single worker or distributed on DLC | dropdown | Yes | single_on_dlc, distribute_on_dlc | Compute mode. Use 'single_on_dlc' for single-node training or 'distribute_on_dlc' for multi-node distributed training. |
| number of worker | number_input | No | 1 | Number of worker nodes. Required when using 'distribute_on_dlc'. |
| cpu machine type | text_input | No | 16vCPU+64GB Mem-ecs.g6.4xlarge | CPU instance type. Required when using 'distribute_on_dlc'. |
| gpu machine type | text_input | Yes | 8vCPU+60GB Mem+1xp100-ecs.gn5-c8g1.2xlarge | GPU instance type. |

### 训练目标检测模型 (Train Object Detection Model)

**Navigation**: Designer > Components > Object detection (easycv)

**Prerequisites**:
- Activated OSS
- Authorized Machine Learning Studio to access OSS

**Steps**:

1. Create a dataset and a labeling job
   - Element: **Create a dataset** (button) — Home page of PAI Designer
   - Notes: Follow the instructions to create a dataset for data labeling.

2. Select the General Template under Object Detection
   - Element: **General Template** (dropdown) — Labeling job creation page
   - Notes: Choose the appropriate template for object detection tasks.

3. Configure label settings
   - Element: **Single-label** (checkbox) — Object Detection Label Configuration section
   - Notes: Select Single-label and enter all your label names.

4. Export labeled results in manifest format to OSS
   - Element: **Export** (button) — Labeling results page
   - Notes: Ensure the exported file is in manifest format for use in training.

5. Add a Read OSS data component
   - Element: **Read OSS data** (panel) — Pipeline editor
   - Notes: Set the OSS Data Path to the path of the exported manifest file.

6. Connect input ports of the Object detection (easycv) component
   - Element: **Training data** (link) — Object detection (easycv) component
   - Notes: Connect the Training data and Validation data input ports to the Read OSS data component.

7. Configure parameters on the Field settings tab
   - Element: **Field settings** (tab) — Object detection (easycv) component
   - Notes: Set parameters like Model type, Data format, Annotation file paths, etc.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Model type | dropdown | Yes | FCOS, YOLOX, YOLOv5, YOLOv7 | Model architecture for training. |
| Data format | dropdown | Yes | DetSourcePAI, COCO | Annotation format for your dataset. |
| Annotation file path for training set | text_input | No | None | Path to the training annotation file. |
| Number of classes | number_input | Yes | 20 | Number of object classes in your dataset. |
| Image scale | text_input | Yes | 320 320 | Image dimensions after resizing (height width). |
| Optimizer | dropdown | Yes | momentum, adam | Optimizer for model training. |
| Initial learning rate | number_input | Yes | 0.01 | Learning rate at the start of training. |
| Training batch size | number_input | Yes | 8 | Number of samples per training iteration. |
| Validation batch size | number_input | Yes | 8 | Number of samples per evaluation iteration. |
| Number of epochs | number_input | Yes | 20 | Total training epochs. |
| GPU machine type | number_input | Yes | 4 | GPU instance type for training. |
| Execution mode | dropdown | Yes | Distributed DLC | Distributed training on DLC. |

### 配置视频分类组件 (Configure Video Classification Component)

**Navigation**: Console > PAI > Machine Learning Designer > Components > Video Algorithm > Offline Training

**Prerequisites**:
- An active Object Storage Service (OSS) instance
- Machine Learning Studio authorized to access OSS

**Steps**:

1. Add two Read File Data components
   - Element: **Read File Data** (button) — Component library

2. Set the OSS Data Path parameter for each component
   - Element: **OSS Data Path** (text_input) — Properties panel
   - Notes: Set to the OSS path of your training data and evaluation data respectively

3. Connect the Read File Data components to the video classification component
   - Element: **train data** (link) — Video classification component
   - Notes: Connect to the train data input port

4. Configure the component parameters
   - Element: **Fields Setting tab** (tab) — Properties panel
   - Notes: Configure parameters such as oss path to save checkpoint, video classification network, numclasses, etc.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| oss path to save checkpoint | text_input | Yes | — | The OSS path where checkpoints are stored |
| oss path to data | text_input | No | — | The OSS directory containing video files |
| oss path to train file | text_input | No | — | The OSS path of the training annotation file |
| oss path to evaluation file | text_input | No | — | The OSS path of the evaluation annotation file |
| oss path to pretrained model | text_input | No | — | The OSS path of a pre-trained model |
| video classification network | dropdown | Yes | x3d_xs, x3d_m, x3d_l, swin_t, swin_s, swin_b, swin_t_bert | The model architecture |
| whether to use multilabel | checkbox | No | true, false | Enables multi-label classification |
| numclasses | number_input | Yes | — | The number of categories |
| learning rate | number_input | Yes | 0.1 (x3d); 0.0001 (swin) | The initial learning rate |
| number of train epochs | number_input | Yes | 10 (default); 300 (x3d recommended); 30 (swin recommended) | The number of training epochs |
| warmup epoch | number_input | Yes | 35 | The number of warmup epochs |
| batch size | number_input | Yes | 32 | The number of samples per training iteration |
| model save interval | number_input | No | 1 | The epoch interval at which a checkpoint is saved |
| use fp 16 | checkbox | Yes | — | Enables FP16 mixed-precision training |
| single worker or distributed on dlc | dropdown | No | single_dlc, distribute_dlc | The execution mode |
| gpu machine type | text_input | No | 8vCPU+60GB Mem+1xp100-ecs.gn5-c8g1.2xlarge | The GPU node specification |

## 常见问题

Q: Where do I find the LVM video processing components in the PAI console?
A: All LVM video processing components are located in Machine Learning Designer under Components > LVM Data Processing (DLC). You can search for specific components like "LVM-Aspect-Ratio Filter" in the component library.

Q: What happens if I leave the Video Data OSS Path field empty when no upstream component is connected?
A: The component will fail to run because it cannot locate your input video data. You must manually specify the OSS directory containing your MP4 videos or the video_meta.jsonl metadata file on the first run.

Q: Can I modify the filtering parameters after creating the component but before running it?
A: Yes, you can freely adjust all parameters in the Field Settings, Parameter Settings, and Execution Tuning tabs before clicking Run. Changes take effect immediately in the current session.

Q: What permissions do I need to access OSS buckets from Machine Learning Designer?
A: Your Alibaba Cloud account must have OSS read/write permissions, and Machine Learning Designer must be explicitly authorized to access your OSS buckets through the Resource Access Management (RAM) service.

Q: Why do most video processing components require a GPU instance type?
A: Video processing tasks like motion analysis, watermark detection, aesthetic scoring, and caption generation rely on deep learning models (e.g., RAM, BLIP, VideoBLIP) that require GPU acceleration for reasonable performance. The console will enforce GPU selection for these components.