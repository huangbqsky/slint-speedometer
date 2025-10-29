# slint-speedometer

GUI 工具包 Slint 1.14 发布，支持强大的图形转换功能，并改进了 Python 集成，并统一文本引擎。
 
本项目是官方提供的demo样例的整理，用于了解这些新功能。

### 主要更新内容：

#### 1、通用化图形转换

新版本将缩放(Scale)和旋转(Rotate)通用化，也就是所有元素都可以进行旋转和缩放变换，不再局限于图像和文本，这使的对元素进行布局变幻时不再考虑父元素的设置，极大的简化了编写的布局逻辑。


#### 2、改进了 Python 集成：

Slint for Python 新增对asyncio的支持 ，直接编写异步代码，允许在 Slint 回调中使用 async，可以开箱即用如 aiohttp 等异步库。Python 集成现在也可以与 Slint 的本地化文件一起使用。作为 Rust 程序员，Slint for Python 方面的改进这里就不过多赘述了。

#### 3、统一文本布局：

Slint 自带四个内置渲染器：FemtoVG、Skia、Qt 以及 Slint 官方渲染器，对于文本，每个渲染器都有各自的字体加载和文本布局机制，本次升级统一了文本引擎（带有 fontique 和 parley ），提升跨平台字体渲染一致性，为富文本支持铺平了道路。


完整变更列表详见ChangeLog：https://github.com/slint-ui/slint/blob/master/CHANGELOG.md#1140---2025-10-21


### 参考资料

Github地址： https://github.com/slint-ui/slint

升级Blog：https://slint.dev/blog/slint-1.14-released

浏览最新文档：https://docs.slint.dev/latest/docs/slint



