# 白球花园 · White Sphere Seasons

一颗会过四季的花球，用 **Three.js r128 + 单文件 WebGL** 做出来的小世界。

> 这个项目是我用 **Vibe Coding（vibecoding）** 的方式做出来的：我负责描述画面、给方向和不断挑问题，AI 负责写代码、调试和迭代。  
> 从一颗白色球体开始，一点点长成草坪、花田、樱花树、池塘、萤火虫和四季。

> **▶ 在线看（进入自动播放 16 秒演示）**：https://velet-flower.github.io/white-sphere-seasons/

## 演示视频

[![点击进入在线页面](demo/cover.jpg)](https://velet-flower.github.io/white-sphere-seasons/)

[▶ 在线播放 16 秒演示](https://velet-flower.github.io/white-sphere-seasons/)

打开在线页面会自动播放这段 16 秒演示，右上角可以跳过。视频里会依次经过春、夏、秋、冬，能看到花球慢慢转、花瓣和萤火虫在动。

GitHub 的文件页不能直接预览 7 MB 的 mp4，点封面或上面的在线地址即可播放；`demo/demo.mp4` 只是源文件。

## 它是什么样的

- 整颗球 360° 覆盖 3D 草坪、花田和薰衣草，不是贴图
- 花球上有 7 种花型：重瓣花、雏菊、郁金香、向日葵、绣球、蓝铃、牵牛
- 花田分布不规则，有疏有密，不会像规则点阵
- 春 / 夏 / 秋 / 冬四套配色，会跟着季节换草坪、花、树、天空和光
- 春天有樱花和花瓣，夏天有萤火虫，秋天是金色草坡，冬天变成雪球
- 球面上有小池塘、小岛、灌木、石头和蘑菇
- 鼠标拖动可以旋转，右下角可以开启自动旋转

## 怎么运行

```bash
git clone https://github.com/Velet-flower/white-sphere-seasons.git
cd white-sphere-seasons
```

直接双击 `index.html` 就能看；如果浏览器限制本地文件，可以起一个本地服务：

```bash
python -m http.server 8000
```

然后打开 `http://localhost:8000`。

> 页面通过 cdnjs 加载 Three.js r128，首次打开需要联网。

## 操作

- 拖动：旋转花球
- 春 / 夏 / 秋 / 冬：切换季节
- 自动旋转：让花球慢慢转起来

## 技术栈

- Three.js r128（cdnjs）
- 单文件 HTML / CSS / JavaScript
- 程序化生成几何体、贴图、花型和四季配色
- 无构建步骤，无框架，无后端

## 关于 Vibe Coding

这不是一个“先写完整技术方案再动工”的项目，而是一次典型的 vibecoding：

1. 先要一颗有星星的白球；
2. 再要花草树木和四季；
3. 再要整颗球都铺满、要 3D、要草坪打底；
4. 再要树下和球面亮度统一；
5. 再要更多花、更多颜色、不规则分布；
6. 最后要一颗花球。

每一次都是一边看截图、一边改参数、一边试错。  
代码是 AI 写的，方向、审美和“哪里不对”的判断是人给的。

## License

代码仅用于学习和交流。Three.js 版权归其作者所有，遵循 MIT License。
