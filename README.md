# Java 面试笔记 · 代码随想录知识星球精华第五版

[**在线阅读**](https://hayyahj.github.io/java-interview-notes/) · [思维导图](https://hayyahj.github.io/java-interview-notes/#s379) · [原版 PDF](./original.pdf) · [Hot 100 Java 题解](https://hayyahj.github.io/hot100-java/)

《代码随想录知识星球精华第五版（Java 篇）》的网页版。全书按 **21 个目录分组、407 个标题**编排，保留 162 张原图和 221 页 PDF。可以按原书顺序通读，也可以隐藏正文，用标题做面试自测。

## 按问题复习

| 复习主题 | 从这里开始 | 接着看 |
| --- | --- | --- |
| Java 基础 | [基本类型与包装类型](https://hayyahj.github.io/java-interview-notes/#s8) | [自动装箱与拆箱](https://hayyahj.github.io/java-interview-notes/#s9) |
| 集合 | [HashMap 的实现与扩容](https://hayyahj.github.io/java-interview-notes/#s151) | [ConcurrentHashMap 的实现](https://hayyahj.github.io/java-interview-notes/#s152) |
| 多线程 | [什么是死锁](https://hayyahj.github.io/java-interview-notes/#s180) | [如何预防和避免死锁](https://hayyahj.github.io/java-interview-notes/#s181) |
| JVM | [JVM 内存结构](https://hayyahj.github.io/java-interview-notes/#s210) | [G1 收集器](https://hayyahj.github.io/java-interview-notes/#s219) |
| Spring | [IoC 与依赖注入](https://hayyahj.github.io/java-interview-notes/#s262) | [Spring AOP](https://hayyahj.github.io/java-interview-notes/#s253) |
| 分布式系统 | [缓存穿透、雪崩与击穿](https://hayyahj.github.io/java-interview-notes/#s313) | [消息中间件](https://hayyahj.github.io/java-interview-notes/#s317) |

## 用「隐藏正文」做一次模拟面试

1. 打开 [多线程](https://hayyahj.github.io/java-interview-notes/#s172)，点击「隐藏正文」，在本章目录中找到「线程池」。
2. 看着标题，先口述什么是线程池、为什么需要它，以及 Java 提供了哪些线程池。
3. 逐节点击「查看原文」核对答案。按 `N` 写下遗漏的要点，按 `B` 收藏需要再看一遍的小节。

遇到结构图可以点击放大，或点击标题旁的页码对照原 PDF。选中文字可划线、换色、局部取消划线或摘录到笔记。

| 快捷键 | 操作 |
| --- | --- |
| `Ctrl + K` 或 `/` | 搜索标题、正文和代码 |
| `J` / `K` | 下一节 / 上一节 |
| `F` | 切换专注阅读 |
| `Esc` | 关闭弹窗或退出专注阅读 |

## 离线阅读与记录迁移

**带着笔记离线读**　打开在线版的「离线数据与备份」，选择「导出随身版」。首次打包时请保持联网，等待配图和 PDF 下载完成。生成的单个 HTML 文件可以离线打开，包含导出时的个人记录，请妥善保管。

**只迁移阅读记录**　进度、收藏、笔记和划线保存在当前浏览器，不会自动跨设备同步。换设备前选择「导出学习记录」，在新设备上用「恢复学习记录」导入 JSON。只想整理笔记时，可以导出 Markdown。

## 本地预览

仓库中的 `index.html` 会按需加载 `assets/` 下的图片和 `original.pdf`。如需本地预览完整站点，下载并解压[仓库 ZIP](https://github.com/haYYahj/java-interview-notes/archive/refs/heads/main.zip)，在包含 `index.html` 的目录中运行以下命令。

```sh
python -m http.server 8000 --bind 127.0.0.1
```

浏览器打开 [http://127.0.0.1:8000/](http://127.0.0.1:8000/)。站点为静态页面，无需构建。原资料的来源与说明见[卷首说明](https://hayyahj.github.io/java-interview-notes/#s1)。
