# Northstar Motion

[在线试用](https://kcorena.github.io/Northstar-Motion/) · [Android 应用](https://github.com/Kcorena/Northstar)

做 Northstar 的悬浮摇杆时，最难调的是手指停下来的那一刻。外圈转过头再弹回来，容易让人以为方向也变了。最后保留了白箭头的即时指向，只让绿色弧线的尾端晚一点收回来。

这里留了七个可以动手试的版本。打开右上角的菜单切换，早期方案也保留了当时的参数。

![拖动中心键、转动外圈、移动整盘的连续演示](motion.gif)

## 试试这三个动作

- **按住中心键往右拉。** 在第 03 和 04 版之间切换，比较手指一侧压平和顺着手势拉长的区别。
- **沿外圈快速换向。** 第 06 版把弧线拉得很长。换到第 07 版，试着划过正北再反转，看箭头和弧线分别停在哪里。
- **拖顶部的六个点，突然停住。** 第 07 版的中心键几乎是圆的，暂停图标会多走一点再回来。

第 07 版默认用短拖尾，中心拖拽 4×，整盘移动 2×。倍数只调图标的位移。点「慢放」可以用 0.4 倍速看回弹。

## 本地运行

下载仓库并解压，直接打开 [index.html](index.html)。每个版本都是独立的 HTML，绘图用 SVG，动画用 `requestAnimationFrame`。不需要安装依赖，也不读取位置。

| 版本 | 试验内容 |
| --- | --- |
| [01](01-press.html) | 圆角变化、局部挤压和回摆 |
| [02](02-dial.html) | 把中心键放回罗盘，加上外圈和拖动把手 |
| [03](03-compression.html) | 对比双侧压缩、单侧受压和速度反馈 |
| [04](04-pull.html) | 调整拉伸方向和尾部弧度 |
| [05](05-icon.html) | 分开调节两种手势下的图标位移 |
| [06](06-trail.html) | 给绿弧两端各加一个弹簧 |
| [07](index.html) | 缩短拖尾，减小回弹，让移动中的中心键保持圆润 |

## English

Seven interactive studies for the [Northstar](https://github.com/Kcorena/Northstar) floating joystick. [Open the demo](https://kcorena.github.io/Northstar-Motion/) or open `index.html` locally. Use the top-right menu to compare versions.

Pull the center button, reverse direction along the rim, then drag the six-dot handle and stop abruptly. In the last version the arrow stays under your finger while the green arc trails behind. The two sliders adjust how far the pause icon travels.

The demos run entirely in the browser. No build step or location access is required.
