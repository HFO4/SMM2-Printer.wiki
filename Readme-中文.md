## SMM2-Printer

使用 LUFA 模拟 Nintendo Switch 的手柄输入，以实现在《超级马力欧创作家2》的关卡评论中自动绘图.

### 评论绘图

这一过程通过使用最小尺寸的笔刷以及十字键进行逐像素绘图实现.

#### 绘制过程

进入关卡评论绘图界面，不要进行额外操作，确保颜色选择为默认的黑色，插入控制器：他会自动与主机同步、重设画笔位置、清空画布并绘图. 在TV模式下绘图会有一些问题，推荐使用 USB-C/USB-A 转接线在掌机模式下绘图（绘图前记得充满电）. 在TV模式下，HDMI连接状态的改变会使主机在短时间内对外部 USB 命令无响应，以至于绘图中像素丢失.这些改变包括关掉电视，或切换HDMI输入.

程序会自顶向下以 Z 字型路径进行绘图。根据你选择的图片及预处理方式，绘图过程花费的时间从30分钟到4小时不等.

此项目在 Teensy2.0 ++ 下测试通过，其他产品尚未测试，但理论可行.

#### 编译并刷入 Teensy 2.0++

到Teensy的网站下載 [Teensy Loader application](https://www.pjrc.com/teensy/loader.html). 对于Linux用户，遵循教程安装 [GCC Compiler and Tools](https://www.pjrc.com/teensy/gcc.html). 对于Windows用户，你需要来自 Atmel 网站的 [latest AVR toolchain](http://www.atmel.com/tools/atmelavrtoolchainforwindows.aspx). (Mac用户注意 - AVR MacPack 现在叫做 AVR CrossPack. 如果其不能正常工作，尝试用`brew`安装 `avr-gcc`.)

接下来，你需要安装 LUFA 库. 你可以在[这个页面](http://www.fourwalledcubicle.com/LUFA.php)的底部下載压缩包. 解压后重命名其目录为`LUFA`, 把他随便放在你喜欢的地方. 然后，下載或克隆本仓库的内容. 接下来，你要确保`makefile`内的`LUFA_PATH`指向上一步中`LUFA`目录中的`LUFA`子目录。

一切准备就绪. 在本项目的目录下打开终端，输入`make`后按回车键开始编译。如果一切顺利的话，终端的输出会提醒你完成构建。按照`Teensy Loader application`下載页面的教程将`Joystick.hex`刷入你的Teensy。

#### 编译并刷入 Arduino UNO R3

你需要将你的 Arduino 切换至 [DFU 模式](https://www.arduino.cc/en/Hacking/DFUProgramming8U2). 你只需要一根跳线就能完成上述工作。请注意，一旦你的板子被刷入本项目后，你需要刷入原始固件以使其变为原始的 Arduino. 你需要安装 AVR GCC Compiler and Tools 来编译本项目. 接下来，你需要按照 Teensy 2.0++ 章节中的教程安装 LUFA 库.

最后，在本项目的目录下打开终端，编辑`makefile`，设置`MCU = atmega16u2`，使用`make`开始编译，按照[DFU mode directions](https://www.arduino.cc/en/Hacking/DFUProgramming8U2)的说明将`Joystick.hex`刷到你的 Arduino UNO R3 中.

#### 使用你自己的图像

绘制的图像数据存储在`image.c`中，你可以使用`png2c.py`生成此文件。你需要准备一张320x180尺寸的.png图像，`png2c.py`会将图像转换为5bpp的一维数组.

`png2c.py` 支持不同种处理模式，例子如下:

| 模式   | 结果                                                       | 参数      | 描述                                |
| -------- | ------------------------------------------------------------ | -------------- | ------------------------------------------ |
| 原始图像 | ![origin](https://github.com/HFO4/SMM2-Printer/raw/master/examples/example.png) | 无             | 原始图像                                   |
| 抖动     | ![dither](https://github.com/HFO4/SMM2-Printer/raw/master/examples/colored_example.png) | 无（默认模式） | 还原度最佳，绘制花费时间最长（通常数小时） |
| 平均     | ![average](https://github.com/HFO4/SMM2-Printer/raw/master/examples/average_example.png) | `-a`           | 还原度一般，但适合二次元矢量图，绘制时间   |
| 黑白     | ![mono](https://github.com/HFO4/SMM2-Printer/raw/master/examples/mono_example.png) | `-m`           | 绘制最快，只使用三种颜色                   |

 你需要 [安装 Python](https://www.python.org/downloads/) 以运行`png2c.py`. 同时，你也需要安装 [Python Imaging Library](https://pillow.readthedocs.io/en/3.0.0/installation.html).

使用示例图像, example.png:

```
$ python png2c.py example.png
```

你可以替换你自己的.png 图像并生成 `image.c` 文件以用于绘制. 

生成黑白模式的图像数据:

```
$ python png2c.py -m example.png
```

要预览结果，只需要添加`-p`参数：

```
$ python png2c.py -p example.png
```