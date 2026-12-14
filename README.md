# SMP_LPR · 树莓派车牌识别与限高提示

2018 年的原型项目，现仅维护文档。树莓派 3B+ 收到超高信号后抓拍车辆，识别车牌，再通过串口把结果交给点阵屏控制器。只想了解识别过程，可以先看单张图片，不必接摄像头、串口或 GPIO。

## 先检查样例和模型

请在仓库根目录运行下列命令。它们只用 Python 3 标准库检查文件和语法，不启动图形界面，也不会接触硬件。

```bash
python -c "from pathlib import Path; files=['config.js','svm.dat','svmchinese.dat','aa.jpg']; print('Missing:', [p for p in files if not Path(p).is_file()])"
python -m py_compile predict.py surface.py send.py
```

预期第一行输出 `Missing: []`，第二行无报错。这一步不验证识别准确率。样例文件为 `aa.jpg`、`bb.jpg`、`cc.jpg`、`ee.jpg`、`ff.jpg` 和 `gg.jpg`。

## 用一张图读懂识别流程

[识别代码](predict.py)先对图像去噪，提取边缘并合并邻近区域，找到可能的车牌。接着按颜色和几何形状筛选候选框，切出字符，再用两套 SVM 分别识别中文省份和字母数字。参数来自 [config.js](config.js)，内容是 JSON；程序使用第一组 `open` 为真的配置。

在已适配的旧环境中，下面的示例从根目录读取两份模型，传入一张图片。不要直接运行 `python predict.py`：该文件末尾仍指向仓库没有附带的 `test/66.jpg`。

```python
from predict import CardPredictor

reader = CardPredictor()
reader.train_svm()  # 两个 .dat 文件都在时，加载已有模型
chars, plate_image, color = reader.predict("aa.jpg")
print("识别到的字符数：", len(chars), "车牌颜色：", color)
```

返回值依次是字符列表、裁出的车牌图和颜色。没有识别到字符时列表可以为空。请使用有权处理的图片，分享结果前遮盖车牌等可识别信息。

## 运行条件与限制

| 场景 | 入口 | 需要核对的条件 |
| --- | --- | --- |
| 单图识别 | [predict.py](predict.py) | Python 3、OpenCV、NumPy。原代码按 `findContours` 返回 3 项解包，并使用 `np.int0`。如果出现解包错误或别名缺失，请先核对版本。 |
| 桌面演示 | [surface.py](surface.py) | 另需带图形桌面的 Tkinter 和 Pillow。运行 `python surface.py` 后选「来自图片」。源码已使用 `Image.LANCZOS`。 |
| 树莓派原型 | [send.py](send.py) | 另需 RPi.GPIO、picamera、pyserial 和匹配的硬件。代码读取 BCM 4，抓拍到 `img_bgr.jpg`，再向 `/dev/ttyAMA0` 分段写入 `#`、车牌、`%`，波特率 9600，编码 GB2312。 |

当前仓库没有锁定完整依赖版本。新版 [OpenCV 的 Python 例子](https://docs.opencv.org/4.x/d4/d73/tutorial_py_contours_begin.html)只接收两个返回值。历史桌面代码每轮重置摄像头计时，不能保证每两秒识别一次；树莓派脚本也会重复初始化串口和模型。请勿把演示当作可直接部署的交通安全设备。

## 维护记录与许可

2026-10-30 移除了未被引用的旧测试文件。历史提交曾包含测试数据库凭据；删除当前文件不等于凭据失效，相关凭据应作废或轮换。请勿在示例、截图或日志中提交口令。

代码许可见 [MIT 许可证](LICENSE)。
