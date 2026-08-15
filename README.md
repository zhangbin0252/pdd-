 PDD Auto Water – Airtest 模拟点击拼多多浇水按钮
https://img.shields.io/badge/Python-3.7%252B-blue
https://img.shields.io/badge/Airtest-1.2.10-orange

我的第一个 Python 小项目 —— 用 Airtest 实现拼多多“多多果园”浇水按钮的自动化点击，解放手指，轻松收菜。

📖 项目简介
本项目基于 Airtest 框架，通过图像识别和模拟触控，自动完成拼多多 App 中“浇水”按钮的点击操作。
适合用于学习移动端自动化测试入门，也可作为日常任务脚本的雏形。

🛠️ 技术栈
Python 3.7+
AirtestIDE（或 Airtest 核心库）
Android 真机 / 模拟器（需开启 USB 调试）

✨ 功能特点
自动识别并点击“浇水”按钮
支持等待元素出现后再执行操作，提高稳定性
轻量级，代码简单易懂，适合新手参考

📱 环境准备
手机或模拟器

开启 开发者模式，并启用 USB 调试
通过数据线连接电脑，或使用无线 ADB

安装 AirtestIDE（推荐）
下载地址：AirtestIDE 官网

IDE 会自动在设备上安装辅助服务 Yosemite（用于屏幕采集和触控）
Python 环境（如需脱离 IDE 运行）

bash
pip install airtest
🚀 使用方式
打开 AirtestIDE，连接您的设备（真机或模拟器）

导入本项目脚本（或新建脚本并粘贴代码）
点击运行按钮，脚本将自动执行：

wait() – 等待浇水按钮出现（内置超时保护）

touch() – 模拟点击按钮

观察日志输出，确认每次点击是否成功

🧪 运行示例
下方是一次成功点击的控制台报告截图：

https://github.com/user-attachments/assets/33fd1540-9bfe-4a09-9875-d5c4418d0d80

📂 核心代码片段
python
from airtest.core.api import *

# 等待浇水按钮出现（最长等待 10 秒）
wait(Template(r"tpl1786761256612.png", record_pos=(0.207, -0.505), resolution=(1080, 2408)),timeout=60)

# 点击按钮
touch(Template(r"tpl1786761300298.png", record_pos=(0.203, -0.559), resolution=(1080, 2408)))


📌 注意事项
屏幕分辨率或主题颜色差异可能导致图像识别失败，建议在目标设备上重新截取按钮模板。

如需循环执行，可加入 while 循环并配合适当延时，避免操作过快被检测。


