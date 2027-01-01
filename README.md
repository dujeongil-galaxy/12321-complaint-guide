# 骚扰电话怎么投诉才管用？12321 举报全流程

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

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

## 友链

同一账号下的其他项目（有 GitHub Pages 的挂网页，没网页的挂仓库页），按建站时间从旧到新排列。

### 教程 · 工具 · 理财

- [投资理财五个公式笔记](https://github.com/dujeongil-galaxy/investment-formulas/blob/main/formulas.md)
- [Git 与 GitHub 中文教程](https://github.com/dujeongil-galaxy/git-github-tutorial)
- [Visa / Mastercard 多币种余额账本](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/)
- [Android 每日打卡提醒](https://github.com/dujeongil-galaxy/android-daily-checkin-reminder)
- [计算机网络入门教程](https://dujeongil-galaxy.github.io/computer-network-beginner-guide/)
- [Windows 安装原理](https://dujeongil-galaxy.github.io/windows-install-principle/)
- [hosts 文件科普](https://dujeongil-galaxy.github.io/hosts-file-explained/)

### 安全 · 维权 · 应急

- [隧道火灾怎么逃生](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [隧道 · 九十秒](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [南京 2·23 高层火灾复盘](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/)
- [车主年检维权指南](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/)
- [手机被盗应急指南](https://dujeongil-galaxy.github.io/phone-stolen-emergency-guide/)
- [职业学校学生权益保护指南](https://dujeongil-galaxy.github.io/vocational-student-rights/)

### 社会事件 · 公共议题

- [莆田系医院名单查询](https://dujeongil-galaxy.github.io/putian-hospital-list/)
- [螃蟹有痛觉吗？](https://dujeongil-galaxy.github.io/crab-pain/)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [师生冲突对比](https://dujeongil-galaxy.github.io/teacher-student-conflict-cases/)
- [家庭教育 · Switch 退货话题讨论](https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/)
- [家庭教育 · 女儿勇敢自信话题](https://dujeongil-galaxy.github.io/daughter-brave-over-docile/)
- [吉首校园正当防卫案](https://dujeongil-galaxy.github.io/jishou-defense-case/)
- [医生该救谁](https://dujeongil-galaxy.github.io/doctor-and-the-accused/)
- [家庭教育 · 懂事孩子吃亏话题](https://dujeongil-galaxy.github.io/docile-kid-loses-out/)
- [深圳“网约车拒绝逆行”争议： 交警核查后的后续](https://dujeongil-galaxy.github.io/shenzhen-wrong-way-case/)
- [宗教治国与女性地位](https://dujeongil-galaxy.github.io/theocracy-and-women/)
- [HPV疫苗：家长签字拒绝后学校仍施压](https://dujeongil-galaxy.github.io/hpv-vaccine-school-pressure/)
- [05后女生的隐私与消费观](https://dujeongil-galaxy.github.io/privacy-and-consumption/)

### 数据 · 观察 · 随笔

- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [双休购 ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)
- [当 手写中文提醒 遇上 跨服IP争议](https://dujeongil-galaxy.github.io/cross-border-etiquette-report/)

### 站点入口

- [站点首页](https://dujeongil-galaxy.github.io/) —— 同一账号下所有项目的入口

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
