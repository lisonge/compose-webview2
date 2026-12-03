# 0.1.2

- 新增 `WebViewState.isContentReady`：当前文档 DOMContentLoaded 之后捕获的帧交付 Compose 后置为 true，接受新导航或创建新会话时重置，可用于切换网页占位加载与标题栏加载提示。
- 此状态不保证首次内容绘制或图片、字体、异步渲染全部完成。
- 更新 Kotlin 2.5.0、Compose/Material3 1.13.0、Ktor 3.6.2、Serialization 1.13.0、Gradle 9.9.3 和 WebView2 SDK 1.0.4370.26。
- 补充慢资源期间内容就绪与导航重置检查；原生导航、捕获、后台 24 项检查和关闭帧保持验证通过，窗口激活次数为 0。

当前为实验版本；真实键盘／中文 IME、跨屏 DPI 和长时间运行仍待完整验收。
