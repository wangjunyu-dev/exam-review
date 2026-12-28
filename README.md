# 期末冲刺刷题站 · Exam Sprint

> 三门专业课的期末复习页：按考点分层、答完即看讲解、进度存在本地浏览器里。纯静态，无后端。

[![Static](https://img.shields.io/badge/static-HTML%20only-brightgreen)](#)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

**在线使用**：开启 GitHub Pages 后访问 `https://18179345965.github.io/exam-review/`

## 为什么自己写刷题页

市面上的刷题 App 有三件事不合用：题库不是本校考纲、讲解藏在付费墙后面、进度绑账号还带广告。这几门课的期末是"范围窄、题型固定"，真正有用的是**按考点把题归类，做完立刻看讲解，错了能标记出来回头再看**。

所以每门课自己整理了一份，做成单文件网页：手机打开就能刷，进度存 `localStorage`，刷新不丢。

## 包含哪些

| 页面 | 课程 | 特点 |
|---|---|---|
| [计组期末冲刺](quiz/co-sprint.html) | 计算机组成原理 | 精简强化版，按必会 / 掌握分层，考前两小时能用 |
| [数据库期末冲刺](quiz/db-review.html) | 数据库原理与设计 | 考点分组 + 必会 / 掌握 / 易错标注 |
| [Java 期末冲刺](quiz/java-review.html) | Java 程序设计 | 全考点覆盖，每题可即时查讲解与易错点 |

入口页：`index.html`（一个深色卡片式导航）

## 设计取舍

- **单文件 HTML**：一门课一个文件，直接双击就能用，不需要装环境、不需要起服务
- **考点先行**：题目按考点分组而不是按章节顺序，因为复习时是"补漏洞"而不是"从头学"
- **即时讲解**：答完就能展开解析、考点、易错点，不来回跳页
- **本地进度**：`localStorage` 记掌握状态与作答记录，换设备不迁移（故意的，不收集任何数据）
- **移动优先**：手机上单手能刷，字号与点击区域按触屏调过

## 跑起来

```bash
# 直接双击 index.html，或者
python -m http.server 8000   # 然后访问 http://127.0.0.1:8000
```

## 目录

```
exam-review/
├─ index.html          导航页
└─ quiz/
   ├─ co-sprint.html   计组
   ├─ db-review.html   数据库
   └─ java-review.html Java
```

## 说明

题目面向本校课程考纲整理，答案与解析是复习过程中的理解，**不保证与官方答案一致**，仅供复习参考。页面不含任何统计脚本，所有数据留在你自己的浏览器里。

## License

MIT，见 [LICENSE](LICENSE)。
