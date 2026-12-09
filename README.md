# 骚扰电话怎么投诉才管用？12321 举报全流程

> 拉黑只是让自己的手机关门，投诉才是从运营商那头掐线。
> 在线版：https://dujeongil-galaxy.github.io/12321-complaint-guide/

一个纯静态单页，讲清「骚扰电话投诉」这件事：为什么拉黑没用、12321（网络不良与垃圾信息举报受理中心）该走哪个入口、号码格式怎么填、以及投诉累计之后运营商会怎么处理。

单文件 `index.html`，无外部依赖、无构建、无跟踪脚本，双击即可打开。

## 这个页面回答什么

- **拉黑为什么治不了骚扰电话**：拉黑只作用于你的手机，对方拨打名单里你的号码依然是活号，换个号继续打。
- **12321 是什么**：全称网络不良与垃圾信息举报受理中心，由工业和信息化部委托中国互联网协会设立，骚扰电话、垃圾短信都归它受理。
- **投诉是怎么生效的**：线索转给运营商，同一号码投诉累计超过三次后核实处置；工信部整治骚扰电话的文件明确，不符合使用规范的电话线路一律关停。
- **具体怎么操作**：官网「投诉非受邀商业电话」入口，或公众号，同一套表单，一分钟内提交。
- **哪里最容易填错**：手机号中间不能带空格，座机用短横线连接区号；骚扰形式勾「人工骚扰」，通话时长选「三分钟以下」。

## 页面结构

| 区块 | 内容 |
| --- | --- |
| 开篇 | 一天三个 → 一月一两个的真实变化 |
| 对比 | 拉黑（成本≈0）vs 投诉（成本↑↑） |
| 定义 | 12321 的机构属性与受理范围 |
| 原理 | 从提交投诉到源头关停的四步 |
| 操作 | 官网 / 公众号两个入口 |
| 细节 | 号码格式与填表要点 |
| 常见问题 | FAQ，带 FAQPage 结构化数据 |

## 技术说明

- 单 HTML 文件，CSS 与 JS 全部内联，零依赖、零构建。
- 滚动入场用 `IntersectionObserver`，右侧章节指示与顶部进度条为原生实现。
- 尊重 `prefers-reduced-motion`；禁用脚本时有 `<noscript>` 兜底，内容照常可读。
- 自带 `<title>`、`description`、Open Graph、canonical、JSON-LD（HowTo + FAQPage）与 `sitemap.xml`。

## 本地预览

```bash
python -m http.server 8123 --bind 127.0.0.1 --directory .
# 打开 http://127.0.0.1:8123/
```

## 关键词

骚扰电话 · 12321 · 投诉骚扰电话 · 举报骚扰电话 · 非受邀商业电话 · 垃圾短信举报 · 拉黑没用 · 工信部 · 运营商关停

## 免责

内容整理自公开科普视频观点，具体受理范围、材料要求与处理时效以 12321 官方页面为准。本仓库与 12321、工信部无隶属关系。

<!-- FLN:START -->
## 友链

同一账号下的其他项目，内容各自独立，按兴趣自取：

- [Git 与 GitHub 中文教程](https://github.com/dujeongil-galaxy/git-github-tutorial)
- [隧道火灾逃生模拟](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [隧道火灾逃生指南](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [Q 宠游戏收藏](https://qpetlover.cn/QPetGamesWeb/)
- [投资理财五个公式](https://github.com/dujeongil-galaxy/investment-formulas)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [关于疼痛的观察笔记](https://dujeongil-galaxy.github.io/crab-pain/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [双休购 · 查公司双休评级](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)
- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [站点首页](https://dujeongil-galaxy.github.io/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [莆田系医院名单](https://dujeongil-galaxy.github.io/putian-hospital-list/)

<!-- FLN:END -->
