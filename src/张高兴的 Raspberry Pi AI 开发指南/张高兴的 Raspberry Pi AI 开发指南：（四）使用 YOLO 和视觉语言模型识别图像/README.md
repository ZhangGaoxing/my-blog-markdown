[TOC]

之前的博客中，介绍过如何使用 YOLO 进行目标检测。除了目标检测模型，现在的一些大模型也可以理解图像。例如给模型一张照片，它就能回答图片中有哪些物体、物体在什么位置。

既然都能识别图像，那么 YOLO 和视觉语言模型（VLM）有什么区别？能不能直接用视觉语言模型代替 YOLO？下面在 Raspberry Pi 5 上，对同一组图片分别进行目标检测和图像问答，看看两种模型的结果有什么不同。

## YOLO 与 VLM

YOLO（You Only Look Once）是一种目标检测模型。对于输入的图像，模型会输出目标的类别、位置和置信度，再根据这些数据在图像中绘制检测框。例如识别到一个杯子，结果中会包含类别、杯子所在的矩形区域，以及模型对这次检测的置信度。

YOLO 可以检测哪些类别，取决于模型训练时使用的数据集。例如常见的 COCO 预训练模型可以识别 `person`、`cup`、`bottle` 等类别。如果需要检测数据集之外的物体，通常需要准备数据集并进行训练。关于 YOLO 的训练过程，可以参考之前的博客。

VLM（Vision-Language Model）可以同时处理图像和文字。除了给模型一张图片，还可以输入一个问题，例如“图片中有哪些物体？”“杯子在键盘的左边还是右边？”。模型会结合图像和问题生成文字回答。不同视觉语言模型支持的输入和输出能力并不完全相同，这里使用的是 Gemma 4 E2B。

![](./1.png)

## 什么是 LiteRT-LM

LiteRT 是 Google 面向设备端的推理运行时，可以在手机、电脑和边缘设备上运行经过适配的机器学习模型。LiteRT-LM 是建立在 LiteRT 之上的生成式模型推理框架，提供模型加载、对话管理、文本生成和多模态输入等功能。它支持 CPU、GPU 等不同的运行后端，但具体支持情况还要看设备、模型和运行时版本。

![](./2.png)

需要注意，LiteRT-LM 本身不是大模型，它负责加载和运行模型。本文使用 Gemma 4 E2B 用于理解图像和生成回答的模型。通过 LiteRT-LM 的 Python API，可以创建 `Engine` 加载 `.litertlm` 模型，再创建 `Conversation`，将图片和问题一起发送给模型。

## 准备工作

### 硬件与模型

本文使用 Raspberry Pi 5，不需要额外的 AI 加速模块，当然你也可以使用其他设备完成下面的实验，代码是通用的。软件使用 Raspberry Pi OS 64 位系统和 Python 3.11 或更新版本，建议使用 8 GB 内存的 Raspberry Pi 5。

执行以下命令，确认 Python 版本，如果创建虚拟环境时提示缺少 `venv`，可以先安装系统的 `python3-venv` 包。

```shell
python3 --version
sudo apt install -y python3-venv
```

本文使用的模型如下：

| 模型 | 运行位置 | 用途 |
| :-: | :-: | :-: |
| YOLO26n | Ultralytics、CPU | 目标检测 |
| Gemma 4 E2B | LiteRT-LM、CPU | 图像问答 |

### Python 环境

首先创建 Python 虚拟环境，然后安装 YOLO、LiteRT-LM 和模型下载工具：

```shell
# 创建文件夹
mkdir -p ~/yolo-vlm-demo
cd ~/yolo-vlm-demo
# 创建虚拟环境
python3 -m venv .venv
source .venv/bin/activate
# 安装包
python -m pip install "ultralytics==8.4.250" "litert-lm-api==0.21.0" huggingface_hub
```

### 下载模型

首先创建保存模型和图片的文件夹：

```shell
mkdir -p models original images results
```

YOLO26n 的权重文件 `yolo26n.pt` 可以从 [Ultralytics 的模型发布页面](https://github.com/ultralytics/assets/releases)下载，这里使用以下命令将文件保存到 `models` 文件夹中：

```shell
curl -fL -o models/yolo26n.pt \
  https://github.com/ultralytics/assets/releases/download/v8.4.0/yolo26n.pt
```

接着使用 Hugging Face 命令行工具下载适用于 LiteRT-LM 的 Gemma 4 E2B 模型：

```shell
hf download litert-community/gemma-4-E2B-it-litert-lm \
  gemma-4-E2B-it.litertlm --local-dir models
```

模型页面在 [Hugging Face](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm)。如果下载时提示需要授权，请先登录 Hugging Face 并按照模型页面的要求同意使用条款，再在树莓派上执行 `hf auth login`。下载完成后，检查 `models/gemma-4-E2B-it.litertlm` 是否存在。

### 准备测试图片

可以使用手机拍摄三张桌面照片，保存为 JPG 格式并放入 `original` 文件夹，例如：

1. `single.jpg`：一台电脑，观察模型能否识别常见物体；
    ![](./3.jpg)
2. `multiple.jpg`：两个杯子和一本书，观察计数和相对位置；
    ![](./4.jpg)
3. `unusual.jpg`：放入一个不属于常见 COCO 类别的物体，例如万用表，观察模型如何描述。
    ![](./5.jpg)

照片不需要完全一样，但建议物体清晰、光线充足，并尽量放在画面中央。拍摄完成后，先自己记录每张照片中有哪些物体、数量和位置，后面再与模型结果对照。

为了让两个模型读取同一份图片，先将原始图片按比例缩放，使最长边不超过 640 像素，再保存为 PNG。这样不会为了适应正方形而裁掉画面，两个模型内部仍会按照各自的要求处理图片。

新建 `prepare_images.py`：

```python
from pathlib import Path
import cv2

source_dir = Path("original")
output_dir = Path("images")
output_dir.mkdir(exist_ok=True)

paths = sorted(source_dir.glob("*.jpg"))
if not paths:
    raise FileNotFoundError("original 文件夹中没有找到 JPG 图片")

for path in paths:
    image = cv2.imread(str(path))
    if image is None:
        raise ValueError(f"无法读取图片：{path}")

    height, width = image.shape[:2]
    scale = min(1.0, 640 / max(width, height))
    resized = cv2.resize(
        image, (max(1, round(width * scale)), max(1, round(height * scale))),
        interpolation=cv2.INTER_AREA
    )

    output_path = output_dir / f"{path.stem}.png"
    if not cv2.imwrite(str(output_path), resized):
        raise OSError(f"无法保存图片：{output_path}")
    print(f"{path} -> {output_path}")
```

运行程序：

```shell
python prepare_images.py
```

## 使用 YOLO 检测图像

新建 `run_yolo.py`，加载 YOLO26n 模型，并依次处理 `images` 文件夹中的图片：

```python
from pathlib import Path
import json
import time
from ultralytics import YOLO

image_paths = sorted(Path("images").glob("*.png"))
if not image_paths:
    raise FileNotFoundError("images 文件夹中没有找到 PNG 图片")

output_dir = Path("results/yolo")
output_dir.mkdir(parents=True, exist_ok=True)
model = YOLO("models/yolo26n.pt")
records = []

for image_path in image_paths:
    start = time.perf_counter()
    result = model.predict(
        source=str(image_path), device="cpu", imgsz=640,
        conf=0.6, verbose=False
    )[0]
    elapsed = time.perf_counter() - start

    detections = []
    for box in result.boxes:
        class_id = int(box.cls[0].item())
        detections.append({
            "class": result.names[class_id],
            "confidence": round(float(box.conf[0].item()), 3),
            "xyxy": [round(float(value), 1) for value in box.xyxy[0].tolist()]
        })

    output_path = output_dir / image_path.name
    result.save(filename=str(output_path))
    records.append({
        "image": image_path.name,
        "elapsed_seconds": round(elapsed, 3),
        "detections": detections
    })
    print(f"{image_path.name}: {detections}")
    print(f"处理耗时：{elapsed:.3f} 秒，检测图像：{output_path}")

with open("results/yolo_results.json", "w", encoding="utf-8") as file:
    json.dump(records, file, ensure_ascii=False, indent=2)
```

代码中的 `conf=0.6` 是置信度阈值，低于阈值的检测结果不会输出。`imgsz=640` 表示 YOLO 推理时会将输入进一步处理为模型使用的尺寸。`xyxy` 依次表示检测框左上角和右下角的坐标，坐标对应输入的 PNG 图片。

运行程序：

```shell
python run_yolo.py
```

运行完成后，`results/yolo` 文件夹中保存了绘制检测框的图片，`results/yolo_results.json` 中保存了类别、置信度和坐标。打开图片，对照自己记录的物体检查是否有漏检、误检，以及检测框是否覆盖目标。

<table>
    <tr>
        <td ><center><img src="6.png"></center></td>
        <td ><center><img src="7.png"></center></td>
        <td ><center><img src="8.png"></center></td>
    </tr>
</table>

## 使用视觉语言模型理解图像

接下来处理同一批图片。新建 `run_vlm.py`：

```python
from pathlib import Path
import json
import time
import litert_lm

image_paths = sorted(Path("images").glob("*.png"))
if not image_paths:
    raise FileNotFoundError("images 文件夹中没有找到 PNG 图片")

question = "请简短描述图片中的物体，以及它们之间的相对位置。看不清楚时请说明。"
records = []
Path("results").mkdir(exist_ok=True)

with litert_lm.Engine(
    "models/gemma-4-E2B-it.litertlm",
    backend=litert_lm.Backend.CPU(),
    vision_backend=litert_lm.Backend.CPU(),
    max_num_tokens=2048
) as engine:
    for image_path in image_paths:
        start = time.perf_counter()
        with engine.create_conversation(max_output_tokens=150) as conversation:
            response = conversation.send_message(
                litert_lm.Contents.of(
                    litert_lm.Content.ImageFile(
                        absolute_path=str(image_path.resolve())
                    ),
                    question
                )
            )
        elapsed = time.perf_counter() - start
        answer = "".join(
            item.get("text", "")
            for item in response.get("content", [])
            if item.get("type") == "text"
        ).strip()
        if not answer:
            raise RuntimeError(f"模型没有返回文字：{image_path}，响应：{response}")

        records.append({
            "image": image_path.name,
            "question": question,
            "answer": answer,
            "elapsed_seconds": round(elapsed, 3)
        })
        print(f"\n图片：{image_path.name}")
        print(f"问题：{question}")
        print(f"回答：{answer}")
        print(f"处理耗时：{elapsed:.3f} 秒")

with open("results/vlm_results.json", "w", encoding="utf-8") as file:
    json.dump(records, file, ensure_ascii=False, indent=2)
```

`Engine` 用于加载模型并管理推理资源。`backend` 和 `vision_backend` 都设置为 CPU，分别用于语言模型和图像处理部分。`Content.ImageFile` 接收图片的绝对路径，`Contents.of()` 将图片和问题放在同一条消息中。

每张图片创建一个新的 `conversation`，避免上一张图片的对话内容影响下一张。`max_num_tokens` 设置会话可用的 token 上限，`max_output_tokens` 限制单次回答的最大 token 数量。模型只加载一次，退出 `with` 代码块时会释放资源。

运行程序：

```shell
python run_vlm.py
```

模型加载和图片推理可能需要一段时间。程序会在终端输出每张图片的回答，并将问题和回答保存到 `results/vlm_results.json`。

```markdown
图片：multiple.png
问题：请简短描述图片中的物体，以及它们之间的相对位置。看不清楚时请说明。
回答：这张图片展示了一个室内场景，看起来像一个客厅或休闲区域。

**主要物体描述：**

1. **沙发 (Sofa):** 占据了画面的大部分右侧区域。它是一张深棕色或灰褐色的布艺沙发，看起来比较舒适。
2. **茶几 (Coffee Table):** 位于画面的前景中心位置。它是一个浅木色的长方形茶几，表面看起来是光滑的木质。
3. **咖啡杯 (Cups):** 两个白色的咖啡杯放在茶几的左侧。
4. **书籍 (Book):** 一本厚厚的、封面有蓝色和橙色图案的书放在茶几的中间。
5
处理耗时：16.693 秒
W0000 00:00:1798104316.744711    1946 mel_filterbank.cc:163] Missing 10 bands  starting at 0 in mel-frequency design. Perhaps too many channels or not enough frequency resolution in spectrum. (fft_length: 257 sample_rate: 16000 mel_channel_count: 128 lower_frequency_limit: 0 upper_frequency_limit: 8000
I0000 00:00:1798104316.749101    1946 stb_image_preprocessor.cc:380] Resize image from 640x427 to 960x624 which will result in 2340 patches to fit the max_num_patches: 2520 limit.

图片：single.png
问题：请简短描述图片中的物体，以及它们之间的相对位置。看不清楚时请说明。
回答：这张图片展示了一个室内场景，看起来像是一个学习或工作的角落。

**主要物体和相对位置描述：**

1. **人 (左侧前景):** 一位深色长发（或卷发）的年轻女性占据了画面的左侧和前景。她侧身对着一个笔记本电脑，似乎正在操作它。她的身体面向右前方（电脑的方向）。
2. **笔记本电脑 (中心):** 一台打开的银色（或浅色）的笔记本电脑是画面的中心焦点。她正用手在键盘和鼠标附近操作电脑。
3. **桌子 (前景/中景):** 一张圆形的木质桌子位于前景，占据了画
处理耗时：14.807 秒
W0000 00:00:1798104321.552076    1946 mel_filterbank.cc:163] Missing 10 bands  starting at 0 in mel-frequency design. Perhaps too many channels or not enough frequency resolution in spectrum. (fft_length: 257 sample_rate: 16000 mel_channel_count: 128 lower_frequency_limit: 0 upper_frequency_limit: 8000
I0000 00:00:1798104321.556448    1946 stb_image_preprocessor.cc:380] Resize image from 589x489 to 864x720 which will result in 2430 patches to fit the max_num_patches: 2520 limit.

图片：unusual.png
问题：请简短描述图片中的物体，以及它们之间的相对位置。看不清楚时请说明。
回答：这张图片展示了一个**多功能测试仪器（可能是万用表或类似的测量设备）**以及一个**电池或电源适配器**。

**主要物体描述：**

1.  **测试仪器（左侧）：** 这是一个黑色、手持式的电子测量设备。它有一个明显的**压力表/显示器**（显示了“OHMS”、“DCV”、“ACV”等单位），以及一个**旋钮**，用于选择测量功能或设置。设备底部连接有多个端口，包括一个**USB接口**（或类似数据端口）和一个**接地/负极（黑线）**和**正极（红线）**的连接部分。
2.  **电源适配
处理耗时：14.812 秒
```

## 对比结果

现在可以打开同一张原图、`results/yolo` 中的检测图，以及 `results/vlm_results.json` 中对应的回答，进行观察对比。

例如，面对两个杯子的照片，YOLO 的检测框数量可以用来统计杯子，但前提是每个杯子都被正确检测，且没有重复检测。VLM 可以用文字回答数量或位置，但这不代表它的计数一定正确。对于万用表这样的物体，VLM 可能给出更灵活的描述，也可能把它认成其他设备，需要对照原图判断。

两个程序都记录了单次处理耗时，虽然两者都使用 CPU，但任务、运行时和输出内容不同，且 VLM 的回答长度会影响耗时。你会发现 YOLO 处理一张图片通常会在 1s 内完成，而 VLM 却要花数倍的时间进行推理。

## 总结

通过这次对比可以看到，YOLO 和视觉语言模型虽然都处理图像，但使用方式并不一样。需要目标的类别、坐标，或者需要进一步统计、跟踪时，目标检测模型提供的数据更直接；需要结合问题描述画面时，视觉语言模型使用起来更灵活，但它的文字回答仍然需要核对。

实际项目中也可以把两者结合起来：先使用目标检测模型筛选需要关注的画面，再根据需要将画面交给视觉语言模型描述。最终还要根据场景的实时性选择不同的技术，如果场景的实时性要求较高，VLM 目前还不是最好的选择。
