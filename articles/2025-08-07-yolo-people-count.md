---
title: YOLO 实时人数统计：从「能跑」到「跑得顺」的五个版本
date: 2025-08-07
tags: [Python, YOLO, OpenCV, PyTorch, 计算机视觉]
category: 计算机视觉
description: "影院里实时数人头，从单文件脚本一路迭代到跑得顺的五个版本，峰值和均值落进 CSV。"
---

需求很具体：影院/场馆里实时数人头。摄像头对着银幕前那片区域，画面里有多少人，屏幕上就显示多少，同时把每一场的峰值、均值记进 CSV，方便复盘上座率。

第一版跑通之后问题一堆：窗口小得看不清、每帧都推理把显卡吃满、画面里所有东西都画绿框分不清谁是谁。于是就有了后面四个版本。这篇把五个版本的演进过程整理一遍，最后给一份能直接跑的完整脚本。

> 仅作技术记录。文中代码不含任何真实摄像头地址、密钥或场地信息。

## 一、整体设计

不管哪个版本，骨架是一样的四层：

- **取流**：`cv2.VideoCapture`，摄像头索引或视频文件都行
- **增强**：暗光时先做一层亮度增强，再喂给检测器
- **检测**：YOLOv8，只关心 `person` 这一类
- **记录**：每 5 秒写一行 CSV（时间 / 当前人数 / 峰值），开场结束各存一份场次统计

检测这部分我一开始想做的不是直接调 YOLO，而是「先过一个暗光增强网络，再检测」，也就是把增强模块接到检测器前面，做成一个端到端的 `Dark_YOLO`。所以先有下面这两个模块。

### 暗光增强：图像域预处理

`DarkEnhancer` 走的是传统图像处理路线 —— 转 YUV 只处理 Y 通道，CLAHE 拉局部对比度，再用导向滤波压噪声、保留边缘：

```python
# --- 暗光处理模块 ---
class DarkEnhancer:
    def __init__(self, mode='simulated'):
        """暗光增强处理器"""
        self.mode = mode
        self.clahe = cv2.createCLAHE(clipLimit=3.0, tileGridSize=(8, 8))
        
    def process_infrared(self, frame):
        """红外图像增强处理"""
        if self.mode == 'real':
            return cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        
        # 模拟红外处理
        yuv = cv2.cvtColor(frame, cv2.COLOR_BGR2YUV)
        y_channel = yuv[:, :, 0]
        enhanced = self.clahe.apply(y_channel)
        
        # 导向滤波保留边缘
        guided = cv2.ximgproc.guidedFilter(
            guide=y_channel, 
            src=enhanced, 
            radius=10,
            eps=0.01
        )
        return cv2.resize(guided, (frame.shape[1], frame.shape[0]))


# --- 重新设计的暗光优化模型（避免维度问题）---
```

### 暗光增强：网络域模块

网络这边是一个简化版 Retinexformer：把 640×640 的图切成 20×20 共 400 个 32×32 的 patch，每个 patch 展平成 3072 维向量，投影到 256 维，过两层 Transformer，再投影回原维度拼回图像。

```python
class AttentionBlock(nn.Module):
    def __init__(self, dim, num_heads=4):
        super().__init__()
        self.norm = nn.LayerNorm(dim)
        self.attn = nn.MultiheadAttention(dim, num_heads, batch_first=True)
        
    def forward(self, x):
        x = self.norm(x)
        attn_output, _ = self.attn(x, x, x)
        return x + attn_output


class Retinexformer(nn.Module):
    def __init__(self, img_size=640, patch_size=32):
        super().__init__()
        # 计算patch数量和尺寸
        self.patch_size = patch_size
        self.num_patches = (img_size // patch_size) ** 2  # 640/32=20 → 20×20=400个patch
        self.patch_dim = 3 * patch_size * patch_size  # 3通道 × 32×32
        
        # 投影层：将每个patch转换为特征向量
        self.proj = nn.Linear(self.patch_dim, 256)
        
        # 位置嵌入
        self.pos_embed = nn.Parameter(torch.randn(1, self.num_patches, 256))
        
        # Transformer注意力块
        self.attention_blocks = nn.Sequential(
            AttentionBlock(256),
            AttentionBlock(256)
        )
        
        # 输出层：将特征映射回图像空间
        self.output_proj = nn.Linear(256, self.patch_dim)
        
    def forward(self, x):
        # x形状: [batch, 3, H, W]，预期H=W=640
        batch_size = x.shape[0]
        
        # 将图像分割为patch
        # [batch, 3, 640, 640] → [batch, 3, 20, 32, 20, 32]
        x = x.unfold(2, self.patch_size, self.patch_size).unfold(3, self.patch_size, self.patch_size)
        # 调整形状 → [batch, 400, 3, 32, 32]
        x = x.permute(0, 2, 4, 1, 3, 5).contiguous().view(batch_size, self.num_patches, 3, self.patch_size, self.patch_size)
        # 展平每个patch → [batch, 400, 3072] (3072=3×32×32)
        x = x.view(batch_size, self.num_patches, -1)
        
        # 投影到特征空间
        x = self.proj(x)  # [batch, 400, 256]
        
        # 添加位置嵌入
        x = x + self.pos_embed  # [batch, 400, 256]
        
        # Transformer处理
        x = self.attention_blocks(x)  # [batch, 400, 256]
        
        # 映射回图像空间
        x = self.output_proj(x)  # [batch, 400, 3072]
        
        # 重构图像
        x = x.view(batch_size, self.num_patches, 3, self.patch_size, self.patch_size)  # [batch, 400, 3, 32, 32]
        x = x.permute(0, 2, 1, 3, 4)  # [batch, 3, 400, 32, 32]
        
        # 重组patch为完整图像
        x = x.view(batch_size, 3, 20, 20, self.patch_size, self.patch_size)  # [batch, 3, 20, 20, 32, 32]
        x = x.permute(0, 1, 2, 4, 3, 5).contiguous()  # [batch, 3, 20, 32, 20, 32]
        x = x.view(batch_size, 3, 640, 640)  # [batch, 3, 640, 640]
        
        return x
```

拼起来就是检测器：

```python
class Dark_YOLO(nn.Module):
    def __init__(self, base_model):
        super().__init__()
        self.retinex = Retinexformer()
        self.detector = base_model  # 保留完整YOLO实例

    def forward(self, x):
        # x形状: [batch, 3, H, W]
        enhanced = self.retinex(x)  # 输出 [batch, 3, 640, 640]
        return self.detector(enhanced)  # 返回Results对象
```

> **这里有个坑先说清楚**：这个 `Retinexformer` 是随机初始化、从来没训练过的，输出层也没有激活函数和归一化，接出来的数值范围完全不受控。所以「暗光模式」实测效果并不比直接对图做 CLAHE 好，GPU 上还多花一份算力。真要用得拿成对的暗光/正常样本训一遍。下面几个版本里我把它保留着当实验分支，但 `dark_mode` 默认走 `auto`，亮度低于 30 才会触发。

## 二、v1：先把流程跑通

第一版只做三件事：读帧、检测、画框 + 中文信息栏。有几个细节值得记一下。

**letterbox**：YOLOv8 的预处理是「等比缩放 + 灰边填充」，自己手写一遍才能保证和 `model()` 内部一致：

```python
    @staticmethod
    def letterbox(im, new_shape=(640, 640), color=(114, 114, 114)):
        shape = im.shape[:2]
        ratio = min(new_shape[0] / shape[0], new_shape[1] / shape[1])
        new_unpad = int(round(shape[1] * ratio)), int(round(shape[0] * ratio))
        dw, dh = new_shape[1] - new_unpad[0], new_shape[0] - new_unpad[1]
        dw /= 2
        dh /= 2
        if shape != new_unpad:
            im = cv2.resize(im, new_unpad, interpolation=cv2.INTER_LINEAR)
        top, bottom = int(round(dh - 0.1)), int(round(dh + 0.1))
        left, right = int(round(dw - 0.1)), int(round(dw + 0.1))
        im = cv2.copyMakeBorder(im, top, bottom, left, right, cv2.BORDER_CONSTANT, value=color)
        return im
```

**中文渲染**：`cv2.putText` 画不了中文，会全是问号。所以框用 `cv2` 画，文字用 PIL 画：

```python
        pil_image = Image.fromarray(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB))
        draw = ImageDraw.Draw(pil_image)
        ...
        draw.text((10, 10), info_text, font=large_font, fill=(255, 0, 0))
        return cv2.cvtColor(np.array(pil_image), cv2.COLOR_RGB2BGR)
```

字体路径要跨平台兜底，Windows 找 `simhei.ttf`，macOS 找 `PingFang.ttc`，Linux 找文泉驿，都没有就退化到默认字体：

```python
    def get_chinese_font(self):
        win_font = "C:/Windows/Fonts/simhei.ttf"
        if os.path.exists(win_font):
            return win_font

        mac_font = "/System/Library/Fonts/PingFang.ttc"
        if os.path.exists(mac_font):
            return mac_font

        linux_fonts = [
            "/usr/share/fonts/truetype/droid/DroidSansFallbackFull.ttf",
            "/usr/share/fonts/truetype/wqy/wqy-microhei.ttc"
        ]
        for font in linux_fonts:
            if os.path.exists(font):
                return font

        current_dir_font = "simhei.ttf"
        if os.path.exists(current_dir_font):
            return current_dir_font

        print("警告：未找到中文字体文件，中文可能显示异常")
        return None
```

**维度自检**：网络拼装最容易死在张量形状上，所以启动时先拿一张全零图跑一遍，错就立刻报出来，而不是等第一帧进来才崩：

```python
    def _warmup_model(self):
        try:
            dummy_input = torch.zeros(1, 3, 640, 640).to(self.device)
            with torch.no_grad():
                self.dark_model(dummy_input)
            print("模型预热成功，维度检查通过")
        except Exception as e:
            print(f"模型预热失败: {str(e)}")
            raise
```

问题也在这时候暴露：默认窗口是 `cv2.WINDOW_AUTOSIZE`，1080P 的画面直接超出屏幕；而且每一帧都推理，显卡 100% 占用、风扇狂转。

## 三、v2：窗口和全屏

改成 `WINDOW_NORMAL` 允许自由缩放，再加一个 `F` 键切全屏：

```python
        # --- 窗口控制方法 ---
    def setup_window(self):
        """初始化窗口设置"""
        cv2.namedWindow(self.window_name, cv2.WINDOW_NORMAL)  # 允许窗口调整大小
        cv2.resizeWindow(self.window_name, self.window_size[0], self.window_size[1])
        
    def toggle_fullscreen(self):
        """切换全屏模式"""
        self.is_fullscreen = not self.is_fullscreen
        if self.is_fullscreen:
            cv2.setWindowProperty(
                self.window_name, 
                cv2.WND_PROP_FULLSCREEN, 
                cv2.WINDOW_FULLSCREEN
            )
        else:
            cv2.setWindowProperty(
                self.window_name, 
                cv2.WND_PROP_FULLSCREEN, 
                cv2.WINDOW_NORMAL
            )
            cv2.resizeWindow(self.window_name, self.window_size[0], self.window_size[1])
```

注意 `setWindowProperty` 切回 `WINDOW_NORMAL` 之后窗口尺寸会丢，得再 `resizeWindow` 一次补回来。

## 四、v3：控制检测频率

这是最有效的一个优化。数的是一屋子人，人数不可能 30fps 地变，所以没必要每帧都推理 —— 每 N 秒检测一次，中间帧直接复用上次的框：

```python
            current_time = time.time()
            if not paused:
                ret, frame = self.cap.read()
                if not ret:
                    break
                
                # 控制检测频率：每隔指定时间才执行一次检测
                if current_time - self.last_detection_time >= self.detection_frequency:
                    self.current_people_count, boxes = self.detect_people(frame)
                    self.last_detection_time = current_time  # 更新最后检测时间
                # 非检测时段保持上一次的检测结果
                
                frame = self.draw_detections
```

命令行加一个 `--frequency`（秒），默认 0.1。实测 1080P + yolov8n，CPU 上检测一帧要 100ms 左右，改成 0.1 秒一次之后实时性基本无损，画面也比之前顺滑。

> 顺带一提：这个参数在最后一次改动里默认值从 `1.0` 改成了 `0.1`，但 `help` 文案忘了同步，还写着「默认1秒一次」。这种不一致在日志里很容易误导，我在最终版里一并修了。

## 五、v4：每个人一种颜色

之前所有框都是同一个绿色，画面里挤十几个人根本数不过来谁是谁。用 HSV 色环上按黄金角（137°）散开取色，任意人数都不会出现相邻两个框颜色接近：

```python
    def get_unique_color(self, index, total):
        """
        为每个索引生成独特的颜色
        index: 目标编号（从1开始）
        total: 目标总数
        """
        # 使用HSV颜色空间生成均匀分布的颜色
        hue = (index * 137) % 180  # 137是质数，确保颜色分布更均匀
        saturation = 100  # 饱和度
        value = 255       # 明度
        
        # 转换HSV到BGR（OpenCV使用BGR格式）
        hsv_color = np.uint8([[[hue, saturation, value]]])
        bgr_color = cv2.cvtColor(hsv_color, cv2.COLOR_HSV2BGR)[0][0]
        
        return (int(bgr_color[0]), int(bgr_color[1]), int(bgr_color[2]))
```

标签背景取框色减 50 的暗色调，白字压上去，对比度够用。

## 六、v5：全类别检测，只数人

最后想让它顺便认出画面里的其他东西（猫、瓶子、椅子之类），于是把 `classes=[0]` 去掉，检测所有类别，但**统计口径只算 person**：

```python
    def parse_multi_object_results(self, results):
        """解析所有物体，但只统计人数"""
        all_boxes = []  # 存储所有物体的信息 (x1, y1, x2, y2, class_id)
        person_count = 0
        
        for result in results:
            for box in result.boxes:
                if box.conf[0] > 0.3:  # 通用置信度阈值
                    x1, y1, x2, y2 = map(int, box.xyxy[0])
                    class_id = int(box.cls[0])  # 获取类别ID
                    
                    # 过滤过小的检测框
                    w, h = x2 - x1, y2 - y1
                    if w > 10 and h > 10:
                        all_boxes.append((x1, y1, x2, y2, class_id))
                        
                        # 只统计人类
                        if class_id == self.person_class_id:
                            person_count += 1
        
        return person_count, all_boxes

    def parse_dark_results
```

绘制时按类别取色 —— person 继续编号 `person 1/2/3`，其他物体直接标类别名。类别名和颜色都从模型自带的 `self.base_model.names` 拿，不用硬编码 80 个 COCO 名字：

```python
        self.class_names = self.base_model.names
        self.person_class_id = 0

        self.class_colors = {}
        for class_id in self.class_names:
            self.class_colors[class_id] = self.get_unique_color(class_id, len(self.class_names))
```

标签位置也从「右上角」挪到了「左上角」，因为人在画面顶边时右上角的标签会画出屏幕。

## 七、踩过的坑

按坑的严重程度排：

**1. `cv2.ximgproc` 不是 OpenCV 自带的**

`guidedFilter` 在 contrib 模块里，装 `opencv-python` 会直接 `AttributeError`，得装 `opencv-contrib-python`：

```bash
pip install opencv-contrib-python
```

**2. patch 展开再拼回很容易搞错维度**

`unfold` 之后是 `[B, 3, 20, 20, 32, 32]`，要变成 `[B, 400, 3072]` 得按 `permute(0, 2, 4, 1, 3, 5)` 重排。拼回去是镜像操作：先 `view` 成 `[B, 400, 3, 32, 32]`，`permute(0, 2, 1, 3, 4)` 变成 `[B, 3, 400, 32, 32]`，再 `view` 成 `[B, 3, 20, 20, 32, 32]`，最后 `permute(0, 1, 2, 4, 3, 5)` 才是 `[B, 3, 20, 32, 20, 32]`。少一步 `contiguous()` 或 permute 顺序写反，图像就会变成「斜条纹拼图」—— 而且不会报错，只会安静地检测不出东西。所以预热自检一定要有。

**3. 未训练的增强网络等于额外的噪声源**

前面提过，`Retinexformer` 没训练过，输出无激活函数约束。如果你只是想要「暗光下能看」，直接用 CLAHE 那条路就够了，别接网络。

**4. pandas 那套统计可以完全不要**

人数记录只写三列，`csv.writer` 就够了，不用为了这点数据引 pandas。

**5. `--frequency` 与 `help` 不一致**

小问题但很烦，参数默认值改了记得同步文案。

## 完整脚本

修完上面这些（删掉不再调用的两个解析函数、`--frequency` 默认值统一为 0.1、标签越界处理），最终版：

```python
# -*- coding: utf-8 -*-
import cv2
import numpy as np
import time
import datetime
import csv
import os
import sys
import torch
import torch.nn as nn
import torch.nn.functional as F
from PIL import Image, ImageDraw, ImageFont
from ultralytics import YOLO


# --- 暗光处理模块 ---
class DarkEnhancer:
    def __init__(self, mode='simulated'):
        """暗光增强处理器"""
        self.mode = mode
        self.clahe = cv2.createCLAHE(clipLimit=3.0, tileGridSize=(8, 8))
        
    def process_infrared(self, frame):
        """红外图像增强处理"""
        if self.mode == 'real':
            return cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        
        # 模拟红外处理
        yuv = cv2.cvtColor(frame, cv2.COLOR_BGR2YUV)
        y_channel = yuv[:, :, 0]
        enhanced = self.clahe.apply(y_channel)
        
        # 导向滤波保留边缘
        guided = cv2.ximgproc.guidedFilter(
            guide=y_channel, 
            src=enhanced, 
            radius=10,
            eps=0.01
        )
        return cv2.resize(guided, (frame.shape[1], frame.shape[0]))


# --- 暗光优化模型 ---
class AttentionBlock(nn.Module):
    def __init__(self, dim, num_heads=4):
        super().__init__()
        self.norm = nn.LayerNorm(dim)
        self.attn = nn.MultiheadAttention(dim, num_heads, batch_first=True)
        
    def forward(self, x):
        x = self.norm(x)
        attn_output, _ = self.attn(x, x, x)
        return x + attn_output


class Retinexformer(nn.Module):
    def __init__(self, img_size=640, patch_size=32):
        super().__init__()
        # 计算patch数量和尺寸
        self.patch_size = patch_size
        self.num_patches = (img_size // patch_size) ** 2  # 640/32=20 → 20×20=400个patch
        self.patch_dim = 3 * patch_size * patch_size  # 3通道 × 32×32
        
        # 投影层：将每个patch转换为特征向量
        self.proj = nn.Linear(self.patch_dim, 256)
        
        # 位置嵌入
        self.pos_embed = nn.Parameter(torch.randn(1, self.num_patches, 256))
        
        # Transformer注意力块
        self.attention_blocks = nn.Sequential(
            AttentionBlock(256),
            AttentionBlock(256)
        )
        
        # 输出层：将特征映射回图像空间
        self.output_proj = nn.Linear(256, self.patch_dim)
        
    def forward(self, x):
        # x形状: [batch, 3, H, W]，预期H=W=640
        batch_size = x.shape[0]
        
        # 将图像分割为patch
        x = x.unfold(2, self.patch_size, self.patch_size).unfold(3, self.patch_size, self.patch_size)
        x = x.permute(0, 2, 4, 1, 3, 5).contiguous().view(batch_size, self.num_patches, 3, self.patch_size, self.patch_size)
        x = x.view(batch_size, self.num_patches, -1)
        
        # 投影到特征空间
        x = self.proj(x)  # [batch, 400, 256]
        
        # 添加位置嵌入
        x = x + self.pos_embed  # [batch, 400, 256]
        
        # Transformer处理
        x = self.attention_blocks(x)  # [batch, 400, 256]
        
        # 映射回图像空间
        x = self.output_proj(x)  # [batch, 400, 3072]
        
        # 重构图像
        x = x.view(batch_size, self.num_patches, 3, self.patch_size, self.patch_size)
        x = x.permute(0, 2, 1, 3, 4)
        x = x.view(batch_size, 3, 20, 20, self.patch_size, self.patch_size)
        x = x.permute(0, 1, 2, 4, 3, 5).contiguous()
        x = x.view(batch_size, 3, 640, 640)
        
        return x


class Dark_YOLO(nn.Module):
    def __init__(self, base_model):
        super().__init__()
        self.retinex = Retinexformer()
        self.detector = base_model  # 保留完整YOLO实例

    def forward(self, x):
        # x形状: [batch, 3, H, W]
        enhanced = self.retinex(x)  # 输出 [batch, 3, 640, 640]
        return self.detector(enhanced)  # 返回Results对象


# --- 主系统整合 ---
class CinemaPeopleCounter:
    def __init__(self, 
                 model_path='yolov8n.pt', 
                 input_source=0, 
                 save_video=True,
                 dark_mode='auto',
                 window_size=(1280, 720),
                 detection_frequency=0.1):
        # 设备初始化
        self.device = 'cuda' if torch.cuda.is_available() else 'cpu'
        print(f"使用设备: {self.device}")
        
        # 窗口设置
        self.window_name = 'CinemaPersonCheck'
        self.window_size = window_size  # (宽度, 高度)
        self.is_fullscreen = False
        
        # 加载基础模型
        self.base_model = YOLO(model_path).to(self.device)
        self.dark_model = Dark_YOLO(self.base_model).to(self.device)
        
        # 预热模型，确保维度正确
        self._warmup_model()
        
        # 暗光处理器
        self.enhancer = DarkEnhancer(mode='simulated')
        self.dark_mode = dark_mode  # auto|always|never
        self.current_mode = 'normal'
        
        # 视频流初始化
        self.cap = cv2.VideoCapture(input_source)
        if not self.cap.isOpened():
            raise Exception(f"无法打开视频源: {input_source}")
        
        # 获取视频参数
        self.frame_width = int(self.cap.get(cv2.CAP_PROP_FRAME_WIDTH))
        self.frame_height = int(self.cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
        self.fps = int(self.cap.get(cv2.CAP_PROP_FPS)) or 30
        
        # 其他初始化参数
        self.save_video = save_video
        self.out = None
        self.current_people_count = 0
        self.max_people_count = 0
        self.people_counts = []
        self.detection_interval = 5
        self.last_record_time = time.time()
        self.session_id = self.generate_session_id()
        self.session_start_time = datetime.datetime.now()
        self.session_active = True
        self.create_output_directories()
        self.csv_writer, self.csv_file = self.init_csv_writer()
        self.font_path = self.get_chinese_font()

        # 检测频率控制
        self.detection_frequency = detection_frequency  # 检测间隔(秒)
        self.last_detection_time = 0  # 上一次检测时间

        # 加载YOLO类别名称（80个COCO数据集类别）
        self.class_names = self.base_model.names  # 从YOLO模型中获取类别名称
        self.person_class_id = 0  # 人对应的类别ID（COCO数据集中固定为0）

        # 为不同类别定义颜色映射
        self.class_colors = {}
        for class_id in self.class_names:
            # 为每个类别生成独特颜色
            self.class_colors[class_id] = self.get_unique_color(class_id, len(self.class_names))

    def _warmup_model(self):
        """预热模型，确保维度正确"""
        try:
            dummy_input = torch.zeros(1, 3, 640, 640).to(self.device)
            with torch.no_grad():
                self.dark_model(dummy_input)
            print("模型预热成功，维度检查通过")
        except Exception as e:
            print(f"模型预热失败: {str(e)}")
            raise


    @staticmethod
    def letterbox(im, new_shape=(640, 640), color=(114, 114, 114)):
        """YOLOv8风格的保持宽高比缩放 + 填充"""
        shape = im.shape[:2]
        ratio = min(new_shape[0] / shape[0], new_shape[1] / shape[1])
        new_unpad = int(round(shape[1] * ratio)), int(round(shape[0] * ratio))
        dw, dh = new_shape[1] - new_unpad[0], new_shape[0] - new_unpad[1]
        dw /= 2
        dh /= 2
        if shape != new_unpad:
            im = cv2.resize(im, new_unpad, interpolation=cv2.INTER_LINEAR)
        top, bottom = int(round(dh - 0.1)), int(round(dh + 0.1))
        left, right = int(round(dw - 0.1)), int(round(dw + 0.1))
        im = cv2.copyMakeBorder(im, top, bottom, left, right, cv2.BORDER_CONSTANT, value=color)
        return im


    # --- 核心功能方法 ---
    def detect_people(self, frame):
        """动态选择检测模式"""
        # 自动模式：根据亮度切换
        if self.dark_mode == 'auto':
            gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
            brightness = cv2.mean(gray)[0]
            if brightness < 30:  # 亮度阈值
                self.current_mode = 'dark'
            else:
                self.current_mode = 'normal'
        
        # 暗光模式处理流程（检测所有物体）
        if self.current_mode == 'dark':
            ir_frame = self.enhancer.process_infrared(frame)
            input_tensor = self.preprocess_image(ir_frame)
            with torch.no_grad():
                results = self.dark_model(input_tensor)
            # 解析结果时区分人和其他物体
            return self.parse_multi_object_results(results)
        
        # 正常模式（检测所有物体）
        # 移除classes=[0]参数，允许检测所有类别
        results = self.base_model(frame, conf=0.5)
        return self.parse_multi_object_results(results)

    # 新增解析多物体结果的方法
    def parse_multi_object_results(self, results):
        """解析所有物体，但只统计人数"""
        all_boxes = []  # 存储所有物体的信息 (x1, y1, x2, y2, class_id)
        person_count = 0
        
        for result in results:
            for box in result.boxes:
                if box.conf[0] > 0.3:  # 通用置信度阈值
                    x1, y1, x2, y2 = map(int, box.xyxy[0])
                    class_id = int(box.cls[0])  # 获取类别ID
                    
                    # 过滤过小的检测框
                    w, h = x2 - x1, y2 - y1
                    if w > 10 and h > 10:
                        all_boxes.append((x1, y1, x2, y2, class_id))
                        
                        # 只统计人类
                        if class_id == self.person_class_id:
                            person_count += 1
        
        return person_count, all_boxes

    def preprocess_image(self, image):
        """图像预处理，确保输入模型的张量维度正确"""
        # 单通道转三通道（复制三次）
        if len(image.shape) == 2:
            img_rgb = np.stack([image]*3, axis=-1)  # [H, W] → [H, W, 3]
        else:
            img_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
        
        # 缩放至YOLO输入尺寸（640x640）
        img_resized = self.letterbox(img_rgb, new_shape=(640, 640))
        
        # 转换为张量并归一化
        img_tensor = torch.from_numpy(img_resized).permute(2, 0, 1).float() / 255.0
        return img_tensor.unsqueeze(0).to(self.device)

    def scale_image(self, image, new_shape, color=(114, 114, 114)):
        """等比例缩放图像并填充至目标尺寸"""
        h, w = image.shape[:2]
        new_h, new_w = new_shape
        
        scale = min(new_w / w, new_h / h)
        scaled_w = int(w * scale)
        scaled_h = int(h * scale)
        
        pad_w = (new_w - scaled_w) // 2
        pad_h = (new_h - scaled_h) // 2
        pad_w_extra = new_w - scaled_w - pad_w
        pad_h_extra = new_h - scaled_h - pad_h
        
        image = cv2.resize(image, (scaled_w, scaled_h), interpolation=cv2.INTER_LINEAR)
        image = cv2.copyMakeBorder(
            image,
            pad_h, pad_h_extra, pad_w, pad_w_extra,
            cv2.BORDER_CONSTANT, value=color
        )
        
        return image, scale, (pad_w, pad_h)


    # --- 窗口控制方法 ---
    def setup_window(self):
        """初始化窗口设置"""
        cv2.namedWindow(self.window_name, cv2.WINDOW_NORMAL)  # 允许窗口调整大小
        cv2.resizeWindow(self.window_name, self.window_size[0], self.window_size[1])
        
    def toggle_fullscreen(self):
        """切换全屏模式"""
        self.is_fullscreen = not self.is_fullscreen
        if self.is_fullscreen:
            cv2.setWindowProperty(
                self.window_name, 
                cv2.WND_PROP_FULLSCREEN, 
                cv2.WINDOW_FULLSCREEN
            )
        else:
            cv2.setWindowProperty(
                self.window_name, 
                cv2.WND_PROP_FULLSCREEN, 
                cv2.WINDOW_NORMAL
            )
            cv2.resizeWindow(self.window_name, self.window_size[0], self.window_size[1])


    # --- 其他辅助方法 ---
    def get_chinese_font(self):
        """获取可用的中文字体路径"""
        win_font = "C:/Windows/Fonts/simhei.ttf"
        if os.path.exists(win_font):
            return win_font
            
        mac_font = "/System/Library/Fonts/PingFang.ttc"
        if os.path.exists(mac_font):
            return mac_font
            
        linux_fonts = [
            "/usr/share/fonts/truetype/droid/DroidSansFallbackFull.ttf",
            "/usr/share/fonts/truetype/wqy/wqy-microhei.ttc"
        ]
        for font in linux_fonts:
            if os.path.exists(font):
                return font
                
        current_dir_font = "simhei.ttf"
        if os.path.exists(current_dir_font):
            return current_dir_font
            
        print("警告：未找到中文字体文件，中文可能显示异常")
        return None
        
    def generate_session_id(self):
        return datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
    
    def create_output_directories(self):
        self.output_dir = "cinema_detections"
        self.video_dir = os.path.join(self.output_dir, "videos")
        self.data_dir = os.path.join(self.output_dir, "data")
        
        for dir_path in [self.output_dir, self.video_dir, self.data_dir]:
            if not os.path.exists(dir_path):
                os.makedirs(dir_path)
    
    def init_csv_writer(self):
        csv_filename = f"{self.session_id}_people_counts.csv"
        csv_path = os.path.join(self.data_dir, csv_filename)
        
        csv_file = open(csv_path, 'w', newline='', encoding='utf-8')
        csv_writer = csv.writer(csv_file)
        csv_writer.writerow(["时间", "当前人数", "最大人数"])
        
        return csv_writer, csv_file
    
    def start_video_writer(self):
        if self.save_video and self.out is None:
            video_filename = f"{self.session_id}_detection.mp4"
            video_path = os.path.join(self.video_dir, video_filename)
            fourcc = cv2.VideoWriter_fourcc(*'mp4v')
            self.out = cv2.VideoWriter(
                video_path, 
                fourcc, 
                self.fps, 
                (self.frame_width, self.frame_height)
            )

    def get_unique_color(self, index, total):
        """
        为每个索引生成独特的颜色
        index: 目标编号（从1开始）
        total: 目标总数
        """
        # 使用HSV颜色空间生成均匀分布的颜色
        hue = (index * 137) % 180  # 137是质数，确保颜色分布更均匀
        saturation = 100  # 饱和度
        value = 255       # 明度
        
        # 转换HSV到BGR（OpenCV使用BGR格式）
        hsv_color = np.uint8([[[hue, saturation, value]]])
        bgr_color = cv2.cvtColor(hsv_color, cv2.COLOR_HSV2BGR)[0][0]
        
        return (int(bgr_color[0]), int(bgr_color[1]), int(bgr_color[2]))

    def draw_detections(self, frame, people_count, all_boxes):
        """绘制所有检测到的物体，区分人类和其他类别"""
        # 先绘制所有物体
        person_index = 1  # 人类编号计数器
        for (x1, y1, x2, y2, class_id) in all_boxes:
            # 获取该类别的颜色和名称
            box_color = self.class_colors.get(class_id, (255, 255, 255))  # 默认白色
            class_name = self.class_names.get(class_id, f"类别{class_id}")
            
            # 绘制边界框
            cv2.rectangle(frame, (x1, y1), (x2, y2), box_color, 2)
            
            # 生成标签（人类带编号，其他物体只显示类别）
            if class_id == self.person_class_id:
                label = f"person {person_index}"
                person_index += 1  # 只递增人类编号
            else:
                label = class_name  # 其他物体显示类别名称（如"cat"、"bottle"）
            
            # 计算标签大小
            label_size, _ = cv2.getTextSize(label, cv2.FONT_HERSHEY_SIMPLEX, 0.5, 2)
            
            # 标签背景（比框颜色稍暗）
            bg_color = (max(0, box_color[0]-50), 
                       max(0, box_color[1]-50), 
                       max(0, box_color[2]-50))
            
            # 标签贴顶时下移，避免画出画面
            label_top = max(label_size[1] + 10, y1)

            # 绘制标签背景和文本
            cv2.rectangle(
                frame, 
                (x1, label_top - label_size[1] - 10), 
                (x1 + label_size[0] + 10, label_top), 
                bg_color, 
                -1
            )
            
            cv2.putText(
                frame, 
                label, 
                (x1 + 5, label_top - 5), 
                cv2.FONT_HERSHEY_SIMPLEX, 
                0.5, 
                (255, 255, 255),  # 白色文本
                2
            )
        
        # 以下是原有的中文文本渲染代码（保持不变）
        pil_image = Image.fromarray(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB))
        draw = ImageDraw.Draw(pil_image)
        
        large_font_size = 30
        small_font_size = 24
        
        try:
            if self.font_path:
                large_font = ImageFont.truetype(self.font_path, large_font_size)
                small_font = ImageFont.truetype(self.font_path, small_font_size)
            else:
                large_font = ImageFont.load_default()
                small_font = ImageFont.load_default()
        except IOError:
            large_font = ImageFont.load_default()
            small_font = ImageFont.load_default()
        
        current_time = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        info_text = f"当前人数: {people_count} | 最大人数: {self.max_people_count}"
        session_text = f"场次: {self.session_id}"
        mode_text = f"模式: {'暗光' if self.current_mode == 'dark' else '正常'}"
        help_text = "操作: [F]全屏 [Q]退出 [P]暂停 [D]切换模式"
        
        draw.text((10, 10), info_text, font=large_font, fill=(255, 0, 0))
        draw.text((10, 50), session_text, font=small_font, fill=(0, 0, 255))
        draw.text((10, 80), current_time, font=small_font, fill=(0, 0, 255))
        draw.text((10, 110), mode_text, font=small_font, fill=(0, 255, 0))
        draw.text((10, frame.shape[0] - 40), help_text, font=small_font, fill=(255, 255, 0))
        
        return cv2.cvtColor(np.array(pil_image), cv2.COLOR_RGB2BGR)
    
    def record_data(self):
        current_time = time.time()
        if current_time - self.last_record_time >= self.detection_interval:
            self.last_record_time = current_time
            current_datetime = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            
            if self.current_people_count > self.max_people_count:
                self.max_people_count = self.current_people_count
            
            self.people_counts.append({
                "time": current_datetime,
                "count": self.current_people_count,
                "max_count": self.max_people_count
            })
            
            self.csv_writer.writerow([current_datetime, self.current_people_count, self.max_people_count])
            self.csv_file.flush()
    
    def end_session(self):
        self.session_active = False
        self.session_end_time = datetime.datetime.now()
        
        stats_filename = f"{self.session_id}_session_stats.txt"
        stats_path = os.path.join(self.data_dir, stats_filename)
        
        with open(stats_path, 'w', encoding='utf-8') as f:
            f.write(f"场次ID: {self.session_id}\n")
            f.write(f"开始时间: {self.session_start_time.strftime('%Y-%m-%d %H:%M:%S')}\n")
            f.write(f"结束时间: {self.session_end_time.strftime('%Y-%m-%d %H:%M:%S')}\n")
            f.write(f"最大观影人数: {self.max_people_count}\n")
            avg_count = (sum(p['count'] for p in self.people_counts) / len(self.people_counts) 
                         if self.people_counts else 0)
            f.write(f"平均观影人数: {avg_count:.2f}\n")
        
        print(f"场次结束。统计信息已保存至 {stats_path}")
        
        self.csv_file.close()
        if self.out:
            self.out.release()
        self.cap.release()
        cv2.destroyAllWindows()

    # --- 主运行循环 ---
    def run(self):
        print(f"场次 {self.session_id} 开始于 {self.session_start_time.strftime('%Y-%m-%d %H:%M:%S')}")
        print(f"检测频率: 每{self.detection_frequency}秒一次")
        print("操作指南: [F]全屏 [Q]结束场次 [P]暂停 [D]手动切换模式")
        
        # 初始化窗口
        self.setup_window()
        
        self.start_video_writer()
        paused = False
        
        while self.session_active:
            current_time = time.time()
            if not paused:
                ret, frame = self.cap.read()
                if not ret:
                    break
                
                # 控制检测频率：每隔指定时间才执行一次检测
                if current_time - self.last_detection_time >= self.detection_frequency:
                    self.current_people_count, boxes = self.detect_people(frame)
                    self.last_detection_time = current_time  # 更新最后检测时间
                # 非检测时段保持上一次的检测结果
                
                frame = self.draw_detections(frame, self.current_people_count, boxes)
                
                self.record_data()
                if self.save_video and self.out:
                    self.out.write(frame)
            
            # 显示窗口
            cv2.imshow(self.window_name, frame)
            key = cv2.waitKey(1) & 0xFF
            
            if key == ord('q'): 
                self.end_session()
                break
            elif key == ord('p'):
                paused = not paused
            elif key == ord('d'):
                self.current_mode = 'dark' if self.current_mode == 'normal' else 'normal'
                print(f"手动切换至: {'暗光模式' if self.current_mode == 'dark' else '正常模式'}")
            elif key == ord('f'):  # 全屏切换
                self.toggle_fullscreen()


if __name__ == "__main__":
    import argparse
    
    parser = argparse.ArgumentParser(description='影院人数实时检测系统（暗光优化版）')
    parser.add_argument('--model', default='yolov8n.pt', help='YOLOv8模型路径')
    parser.add_argument('--source', default='0', help='视频源（摄像头索引/文件路径）')
    parser.add_argument('--no-save', action='store_true', help='禁用视频保存')
    parser.add_argument('--dark', 
                       default='auto', 
                       choices=['auto','always','never'], 
                       help='暗光模式: auto(自动) | always(强制) | never(禁用)')
    parser.add_argument('--window-width', type=int, default=1280, help='窗口宽度')
    parser.add_argument('--window-height', type=int, default=720, help='窗口高度')
    parser.add_argument('--frequency', type=float, default=0.1,
                           help='检测频率(秒)，默认 0.1 秒一次')
    
    args = parser.parse_args()
    source = int(args.source) if args.source.isdigit() else args.source
    
    try:
        counter = CinemaPeopleCounter(
            model_path=args.model,
            input_source=source,
            save_video=not args.no_save,
            dark_mode=args.dark,
            window_size=(args.window_width, args.window_height),
            detection_frequency=args.frequency
        )
        counter.run()
    except Exception as e:
        print(f"系统错误: {str(e)}")
```

启动方式：

```bash
# 默认摄像头，自动暗光判断
python counter.py

# 指定视频文件，不保存录像，每 0.5 秒检测一次
python counter.py --source test.mp4 --no-save --frequency 0.5

# 强制走暗光增强分支 + 自定义窗口大小
python counter.py --dark always --window-width 1600 --window-height 900
```

跑起来后按键：`F` 全屏 / `Q` 结束场次 / `P` 暂停 / `D` 手动切模式。结束时 `cinema_detections/` 下会有录像、CSV 和一份场次统计 txt。

## 小结

五个版本下来，真正影响体验的是两件事：**别每帧都推理**，以及**让框可区分**。网络结构那部分是锦上添花 —— 甚至在我这里它是减分的，因为没训练。

如果要继续往上做，我会砍掉 `Retinexformer`，换成：

1. 单纯的 CLAHE + 导向滤波做前置增强，稳定、零成本
2. 换成 `yolov8s` 或 `yolo11n`，小目标召回明显好一些
3. 加一个简单的 IoU 跟踪（ByteTrack），把「人数」从「框数」变成「进出计数」，这样短暂遮挡不会让人数跳变

第三条才是这类场景真正的痛点 —— 现在这版只是数「这一帧有几个框」，一有人弯腰或者被挡住，数字就会掉。
