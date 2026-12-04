---
title: 仿百度「框选区域识别人数」：Tkinter + YOLOv8 做一个区域进出计数工具
date: 2025-09-16
tags: [Python, YOLO, OpenCV, Tkinter, 目标跟踪]
category: 计算机视觉
description: "仿百度框选区域识别人数：Tkinter 画多边形区域，配 YOLOv8 做进出计数。"
---

百度有个能力叫「人体分析-人流量统计」，支持在画面上画一个多边形区域，统计区域内人数、进出人数。用起来挺方便，但一到要落地就麻烦：要么按量计费，要么得把视频流传到云上。

自己做一个也不难。YOLOv8 自带 `track()`，能给出稳定的 track id；只要判断每个 id 的中心点什么时候跨进/跨出区域边界，进出计数就出来了。

这篇写的是做个带 GUI 的小工具：能选视频源、能预览、能用鼠标框选统计区域、能实时显示进入/离开/当前人数。

> 仅作技术记录，代码不含任何真实场地、摄像头地址或人员信息。

## 一、整体思路

```
打开视频源 → 预览 → 鼠标拖出矩形区域 → 开始计数
    → 每帧 YOLO.track() 拿到 (bbox, track_id)
        → 算 bbox 中心点
        → 判断中心点是否在区域内
        → 与上一帧状态比较，边沿触发 +1
```

关键在最后两步：**用中心点**而不是 bbox 本身判断归属（否则人站在边界上会反复跳），**用边沿触发**而不是每帧累加。

## 二、YOLO 的 track 接口

`ultralytics` 的 `model.track()` 是在 `predict()` 之上包了一层跟踪器，默认是 ByteTrack：

```python
results = self.model.track(frame, classes=[0], persist=True, conf=0.4)
```

三个参数都得注意：

- `classes=[0]` —— COCO 里 `0` 是 `person`。不筛类别的话，椅子、背包都会被当成目标，`track_id` 池会爆
- `persist=True` —— **必须开**。不加的话每次调用都重建跟踪器，track id 每帧都从 1 开始，计数完全失效
- `conf=0.4` —— 默认 0.25 在小目标上误检较多，调到 0.4 干净些

拿结果：

```python
if results[0].boxes.id is not None:
    boxes = results[0].boxes.xyxy.cpu().numpy()
    ids = results[0].boxes.id.cpu().numpy().astype(int)
```

`boxes.id` 可能是 `None`——画面里没检测到人时就是 None，必须判空，否则 `AttributeError`。

## 三、用中心点判断归属

```python
x1, y1, x2, y2 = box
center_x = (x1 + x2) / 2
center_y = (y1 + y2) / 2
```

为什么用中心点：如果用 bbox 四角或者用 IoU，人一走动框就在抖，边界附近会反复"进入-离开-进入"，计数虚高。中心点相对稳定。

```python
def is_point_in_region(self, x, y):
    if not self.region_set:
        return False
    x1 = min(self.region_start[0], self.region_end[0])
    y1 = min(self.region_start[1], self.region_end[1])
    x2 = max(self.region_start[0], self.region_end[0])
    y2 = max(self.region_start[1], self.region_end[1])
    return x1 < x < x2 and y1 < y < y2
```

`min`/`max` 那四行是必要的——用户可能从右下往左上拖，`region_start` 就不一定是左上角。

## 四、边沿触发计数

```python
def check_region_crossing(self, track_id, current_x, current_y):
    current_in = self.is_point_in_region(current_x, current_y)
    prev_in = self.in_region_status.get(track_id, False)
    self.in_region_status[track_id] = current_in

    if not prev_in and current_in:
        self.enter_count += 1
    elif prev_in and not current_in:
        self.exit_count += 1
```

只在状态**翻转**的那一帧计数。这样一个人在区域内待 100 帧，也只会计 1 次进入。

## 五、这个版本的真实 bug

代码能跑，画面也能出来，但计数不对。我把它跑起来之后发现几个问题，按严重程度排：

### bug 1：鼠标坐标和画面坐标不是同一个空间（最严重）

这是核心功能失效的原因。看这两段：

```python
# 鼠标事件：event.x / event.y 是 Label 控件的坐标
self.region_start = (event.x, event.y)

# 但每帧被 resize 成了固定尺寸
frame = cv2.resize(frame, (800, 500))
```

窗口是 `900x700`，Label 用 `pack(fill=tk.BOTH, expand=True)` 铺满剩余空间，所以 Label 的实际尺寸和 `800x500` 不一样。于是：

- 用户在 Label 上拖出 `(100,100)-(500,400)`
- 这个坐标被直接当成帧坐标去 `is_point_in_region()` 比较
- 但帧只有 `800x500`，YOLO 给的中心点也在 `800x500` 空间里

两套坐标系混用，**框选的位置和实际生效的区域完全对不上**。表现出来就是：明明框住了画面中间，实际统计的却是偏左上的一块。

修法是把鼠标坐标按比例映射回帧坐标：

```python
def to_frame_coords(self, lx, ly):
    """把 Label 坐标映射到 frame 像素坐标"""
    if self.frame_w is None:
        return lx, ly
    lw = self.canvas.winfo_width()
    lh = self.canvas.winfo_height()
    if lw <= 1 or lh <= 1:
        return lx, ly
    return int(lx * self.frame_w / lw), int(ly * self.frame_h / lh)
```

反过来，画框的时候再把帧坐标映射回 Label 坐标。**只要涉及"鼠标 + 缩放后的图"，这一层映射就必须有。**

### bug 2：`processing` 标志把鼠标事件挡掉了

```python
def on_region_drag(self, event):
    if not self.drawing_region or not (self.previewing or self.running) or self.processing:
        return
```

`self.processing` 在处理每一帧时被置 True：

```python
self.processing = True
processed_frame = self.process_frame(frame)
self.processing = False
```

预览循环是 `while self.previewing:` + `time.sleep(0.05)`，也就是说**每 50ms 里有一段时间 processing 为 True**。用户拖动鼠标的事件如果正好落在这段时间，直接被丢弃 → 框选时线条卡顿、跳格，拖快了还会漏掉终点。

这个标志的初衷是防止"处理中"和"用户操作"打架，但用在这里是错的方向：**应该保护共享状态，而不是丢弃用户输入**。正确做法是把框选坐标存到独立变量，处理线程只读，不阻止事件。

### bug 3：`当前人数` 算错了

```python
def update_counts(self):
    self.current_people = max(self.enter_count - self.exit_count, 0)
```

用「累计进入 − 累计离开」当当前人数，两个问题：

- 程序启动时区域里**已经有人**，这些人从未"进入"过，`enter_count` 是 0，但实际有 5 个人 → 显示 0
- 一旦有人被跟踪器丢了 ID 又重建，会多算一次进入，当前人数永久偏高

正确做法是**直接数当前在区域内的 track**：

```python
def update_counts(self):
    in_region = sum(
        1 for tid, inside in self.in_region_status.items() if inside
    )
    self.current_var.set(str(in_region))
```

`enter_count` / `exit_count` 是"过程量"，`in_region` 是"瞬时量"，两者不该互相推导。

### bug 4：`stop_detection` 顺手把区域清了

```python
def stop_detection(self):
    ...
    self.clear_region()   # 里面把 region_set 置 False
```

停一次就得重新框选，很难用。停止应该只停线程，区域保留。

### bug 5：释放摄像头后没置 None

```python
if self.cap:
    self.cap.release()
# 缺 self.cap = None
```

下次 `preview_video` 时 `self.cap` 还是那个已释放的对象，`isOpened()` 返回 False，直接报"无法打开视频源"——看起来像是设备被占用，其实是自己的残留对象。

### bug 6：track 记录无上限，长跑必 OOM

```python
self.track_history[track_id].append((center_x, center_y))
if len(self.track_history[track_id]) > 10:
    self.track_history[track_id].pop(0)
```

轨迹本身限了 10 个点，但 `track_history` 和 `in_region_status` 两个 dict **只增不删**。跑一小时，ByteTrack 产生的 id 会有几千个，全留在内存里。而且被删掉的 id 如果被复用，`in_region_status` 里的旧状态会污染新目标。

得定期清理：

```python
alive = set(ids)
for tid in list(self.in_region_status):
    if tid not in alive:
        del self.in_region_status[tid]
        self.track_history.pop(tid, None)
```

## 六、修好之后的完整脚本

```python
import os
import threading
import time
import tkinter as tk
from tkinter import filedialog, messagebox, ttk

import cv2
import numpy as np
from PIL import Image, ImageDraw, ImageFont, ImageTk
from ultralytics import YOLO

FRAME_W, FRAME_H = 800, 500
PERSON_CLS = 0


def load_font(size=16):
    for p in (
        "C:/Windows/Fonts/simhei.ttf",
        "/System/Library/Fonts/PingFang.ttc",
        "/usr/share/fonts/truetype/wqy/wqy-microhei.ttc",
        "/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc",
    ):
        if os.path.exists(p):
            try:
                return ImageFont.truetype(p, size)
            except OSError:
                continue
    return ImageFont.load_default()


class RegionCounter:
    def __init__(self, root):
        self.root = root
        self.root.title("区域人员计数")
        self.root.geometry("900x720")

        self.model = YOLO("yolov8n.pt")
        self.font = load_font()

        self.enter_count = 0
        self.exit_count = 0
        self.in_region = {}

        self.region = None          # (x1, y1, x2, y2) 帧坐标系
        self.dragging = False
        self.drag_start = None
        self.drag_now = None

        self.cap = None
        self.source = 0
        self.previewing = False
        self.counting = False

        self.build_ui()
        self.canvas.bind("<ButtonPress-1>", self.on_down)
        self.canvas.bind("<B1-Motion>", self.on_drag)
        self.canvas.bind("<ButtonRelease-1>", self.on_up)
        self.root.protocol("WM_DELETE_WINDOW", self.on_close)

    # ---------- 坐标映射 ----------
    def label_to_frame(self, lx, ly):
        lw, lh = self.canvas.winfo_width(), self.canvas.winfo_height()
        if lw <= 1 or lh <= 1:
            return lx, ly
        return (int(lx * FRAME_W / lw), int(ly * FRAME_H / lh))

    def frame_to_label(self, fx, fy):
        lw, lh = self.canvas.winfo_width(), self.canvas.winfo_height()
        if lw <= 1 or lh <= 1:
            return fx, fy
        return (int(fx * lw / FRAME_W), int(fy * lh / FRAME_H))

    # ---------- UI ----------
    def build_ui(self):
        main = ttk.Frame(self.root, padding=8)
        main.pack(fill=tk.BOTH, expand=True)

        box = ttk.LabelFrame(main, text="视频", padding=5)
        box.pack(fill=tk.BOTH, expand=True)
        self.canvas = tk.Label(box, bg="black")
        self.canvas.pack(fill=tk.BOTH, expand=True)

        ctrl = ttk.LabelFrame(main, text="控制", padding=5)
        ctrl.pack(fill=tk.X, pady=6)

        ttk.Label(ctrl, text="视频源:").grid(row=0, column=0, padx=4)
        self.src_var = tk.StringVar(value="0")
        ttk.Entry(ctrl, textvariable=self.src_var, width=22).grid(row=0, column=1, padx=4)
        ttk.Button(ctrl, text="选文件", command=self.browse).grid(row=0, column=2, padx=4)
        ttk.Button(ctrl, text="预览", command=self.start_preview).grid(row=0, column=3, padx=4)
        self.btn_start = ttk.Button(ctrl, text="开始计数", command=self.start_count, state=tk.DISABLED)
        self.btn_start.grid(row=0, column=4, padx=4)
        ttk.Button(ctrl, text="停止", command=self.stop).grid(row=0, column=5, padx=4)
        ttk.Button(ctrl, text="清除区域", command=self.clear_region).grid(row=0, column=6, padx=4)

        res = ttk.LabelFrame(main, text="结果", padding=5)
        res.pack(fill=tk.X)
        self.enter_var = tk.StringVar(value="0")
        self.exit_var = tk.StringVar(value="0")
        self.now_var = tk.StringVar(value="0")
        ttk.Label(res, text="进入:", font=("SimHei", 12)).grid(row=0, column=0, padx=12)
        ttk.Label(res, textvariable=self.enter_var, foreground="green",
                  font=("SimHei", 15, "bold")).grid(row=0, column=1)
        ttk.Label(res, text="离开:", font=("SimHei", 12)).grid(row=0, column=2, padx=12)
        ttk.Label(res, textvariable=self.exit_var, foreground="red",
                  font=("SimHei", 15, "bold")).grid(row=0, column=3)
        ttk.Label(res, text="当前:", font=("SimHei", 12)).grid(row=0, column=4, padx=12)
        ttk.Label(res, textvariable=self.now_var, foreground="blue",
                  font=("SimHei", 15, "bold")).grid(row=0, column=5)

        tip = ttk.LabelFrame(main, text="操作", padding=5)
        tip.pack(fill=tk.X, pady=6)
        for i, t in enumerate([
            "1. 填视频源（摄像头编号或文件路径）",
            "2. 点预览",
            "3. 在画面上按住左键拖出统计区域",
            "4. 点开始计数；清除区域可重框",
        ]):
            ttk.Label(tip, text=t, font=("SimHei", 10)).grid(row=i, column=0, sticky=tk.W)

    def browse(self):
        p = filedialog.askopenfilename(
            filetypes=[("视频", "*.mp4 *.avi *.mov *.mkv *.flv"), ("全部", "*.*")])
        if p:
            self.src_var.set(p)

    # ---------- 框选 ----------
    def on_down(self, e):
        if not (self.previewing or self.counting):
            return
        self.dragging = True
        self.drag_start = self.label_to_frame(e.x, e.y)
        self.drag_now = self.drag_start

    def on_drag(self, e):
        if not self.dragging:
            return
        self.drag_now = self.label_to_frame(e.x, e.y)

    def on_up(self, e):
        if not self.dragging:
            return
        self.dragging = False
        self.drag_now = self.label_to_frame(e.x, e.y)
        x1, y1 = self.drag_start
        x2, y2 = self.drag_now
        if abs(x2 - x1) < 50 or abs(y2 - y1) < 50:
            messagebox.showwarning("提示", "区域太小，至少 50x50")
            self.drag_start = self.drag_now = None
            return
        self.region = (min(x1, x2), min(y1, y2), max(x1, x2), max(y1, y2))
        self.btn_start.config(state=tk.NORMAL)

    def clear_region(self):
        self.region = None
        self.drag_start = self.drag_now = None
        self.btn_start.config(state=tk.DISABLED)
        self.enter_count = self.exit_count = 0
        self.in_region.clear()
        self.refresh_counts()

    # ---------- 视频 ----------
    def open_cap(self):
        src = self.src_var.get().strip()
        try:
            self.source = int(src)
        except ValueError:
            self.source = src
        cap = cv2.VideoCapture(self.source)
        if not cap.isOpened():
            messagebox.showerror("错误", f"打不开: {self.source}")
            return False
        self.cap = cap
        return True

    def start_preview(self):
        if self.previewing or self.counting:
            return
        if not self.open_cap():
            return
        self.previewing = True
        threading.Thread(target=self.loop_preview, daemon=True).start()

    def start_count(self):
        if not self.region:
            messagebox.showwarning("提示", "先框选区域")
            return
        self.previewing = False
        time.sleep(0.08)
        self.enter_count = self.exit_count = 0
        self.in_region.clear()
        if self.cap is None and not self.open_cap():
            return
        self.counting = True
        self.btn_start.config(state=tk.DISABLED)
        threading.Thread(target=self.loop_count, daemon=True).start()

    def stop(self):
        self.previewing = False
        self.counting = False
        time.sleep(0.1)
        if self.cap is not None:
            self.cap.release()
            self.cap = None
        self.canvas.config(image="")

    def loop_preview(self):
        while self.previewing:
            ok, frame = self.cap.read()
            if not ok:
                self.previewing = False
                break
            self.show(self.render(frame, detect=False))
            time.sleep(0.04)

    def loop_count(self):
        while self.counting:
            t0 = time.time()
            ok, frame = self.cap.read()
            if not ok:
                self.counting = False
                break
            self.show(self.render(frame, detect=True))
            gap = 0.03 - (time.time() - t0)
            if gap > 0:
                time.sleep(gap)

    def render(self, frame, detect):
        frame = cv2.resize(frame, (FRAME_W, FRAME_H))
        if detect and self.region:
            self.detect(frame)
        frame = self.draw_region(frame)
        return frame

    def detect(self, frame):
        res = self.model.track(frame, classes=[PERSON_CLS], persist=True, conf=0.4, verbose=False)
        ids_now = set()
        if res[0].boxes.id is not None:
            boxes = res[0].boxes.xyxy.cpu().numpy()
            ids = res[0].boxes.id.cpu().numpy().astype(int)
            for (x1, y1, x2, y2), tid in zip(boxes, ids):
                ids_now.add(int(tid))
                cx, cy = (x1 + x2) / 2, (y1 + y2) / 2
                inside = self.inside(cx, cy)
                prev = self.in_region.get(tid)
                if prev is None:
                    self.in_region[tid] = inside     # 首次出现不计数
                elif prev != inside:
                    self.in_region[tid] = inside
                    if inside:
                        self.enter_count += 1
                    else:
                        self.exit_count += 1
                cv2.rectangle(frame, (int(x1), int(y1)), (int(x2), int(y2)), (0, 0, 255), 2)
                frame = self.text(frame, f"{'IN' if inside else 'OUT'} #{tid}",
                                  (int(x1), max(int(y1) - 20, 0)), (0, 0, 255))
        # 清理消失的 id
        for tid in list(self.in_region):
            if tid not in ids_now:
                del self.in_region[tid]
        self.refresh_counts()

    def text(self, img, s, pos, color):
        pil = Image.fromarray(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
        ImageDraw.Draw(pil).text(pos, s, font=self.font, fill=color)
        return cv2.cvtColor(np.array(pil), cv2.COLOR_RGB2BGR)

    def inside(self, x, y):
        if not self.region:
            return False
        x1, y1, x2, y2 = self.region
        return x1 < x < x2 and y1 < y < y2

    def draw_region(self, frame):
        if self.region:
            x1, y1, x2, y2 = self.region
            cv2.rectangle(frame, (x1, y1), (x2, y2), (0, 255, 0), 2)
        elif self.dragging and self.drag_start and self.drag_now:
            cv2.rectangle(frame, self.drag_start, self.drag_now, (255, 255, 0), 2)
        return frame

    def refresh_counts(self):
        now = sum(1 for v in self.in_region.values() if v)
        self.root.after(0, lambda: (
            self.enter_var.set(str(self.enter_count)),
            self.exit_var.set(str(self.exit_count)),
            self.now_var.set(str(now)),
        ))

    def show(self, frame):
        img = ImageTk.PhotoImage(Image.fromarray(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)))
        self.root.after(0, lambda: self._paint(img))

    def _paint(self, imgtk):
        self.canvas.imgtk = imgtk
        self.canvas.config(image=imgtk)

    def on_close(self):
        self.previewing = self.counting = False
        if self.cap is not None:
            self.cap.release()
            self.cap = None
        self.root.destroy()


if __name__ == "__main__":
    root = tk.Tk()
    RegionCounter(root)
    root.mainloop()
```

## 七、效果与边界

跑通之后，正面行走、人不重叠的情况下，进出计数基本准。但有几件事得说清：

**当前人数会有 ±1 的抖动。** ByteTrack 在遮挡时会丢 id 再重建，重建后算"新出现"，那一次进入会重复。短时遮挡（1~2 秒）可以用 `max_age` 参数缓解：

```python
self.model.track(frame, classes=[0], persist=True, tracker="bytetrack.yaml")
```

然后在 `bytetrack.yaml` 里把 `track_buffer` 调大（默认 30 帧，调到 60 能容忍 2 秒遮挡）。

**边界抖动会造成计数虚高。** 人站在区域边界上左右晃，中心点反复跨越，进出次数会刷得很难看。加一层滞回（hysteresis）能解决：进入要求进到边界内 20px，离开要求出到边界外 20px。

```python
def inside_with_hysteresis(self, tid, x, y, margin=20):
    """已在区域内时，要真正出到边界外 margin 才算离开；反之亦然"""
    x1, y1, x2, y2 = self.region
    if self.in_region.get(tid):
        return x1 + margin < x < x2 - margin and y1 + margin < y < y2 - margin
    return x1 < x < x2 and y1 < y < y2
```

**密集场景就崩了。** 十个人以上重叠，ByteTrack 的 id 会频繁互换，进出计数完全不可信。这种场景得上 ReID 模型，或者干脆只统计"区域内框数"不做进出。

**推理速度是瓶颈。** `yolov8n` 在 4 核 CPU 上一帧约 80~150ms，也就是 7~12 FPS。视频源 30 FPS 的话会严重掉帧，人走过去可能只被采到两三帧——这也是漏计的主要原因。真要实时，得换 GPU 或者上 `yolov8n.onnx` + OpenVINO。

## 小结

这个工具的技术点其实很少：`track()` + 中心点 + 边沿触发。真正花时间的是两个工程问题：

**坐标空间**。只要有"鼠标 + 缩放显示"的组合，Label 坐标和图像像素坐标就一定不一致，必须显式映射。这类 bug 不崩，只是结果偏，最难发现。

**瞬时量和过程量别互相推导**。`当前人数 = 累计进入 − 累计离开` 这个式子看着成立，实际上忽略了"程序启动时已经在里面的人"和"跟踪 id 丢失"两种情况。想数当前有多少人，就去数当前状态，别用差值反推。

---

参考：<https://ai.baidu.com/ai-doc/BODY/wk3cpyyog>
