<div align="center">

<img src="assets/banner-light.svg" alt="Halen — Make useful things. Keep life simple." width="100%" />

### Test Engineer · API Automation Builder

**让接口测试少一点重复配置，多一点业务验证。**

**简体中文** · [English](README.en.md)

[HALink](https://halink.openqa.eu.org/) · [Blog](https://www.cnblogs.com/hhls1021/) · [Repositories](https://github.com/hhls?tab=repositories) · [Gists](https://gist.github.com/hhls)

![API Testing](https://img.shields.io/badge/API_Testing-0F766E?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-121011?style=flat-square&logo=gnu-bash&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

```yaml
name: Halen
role: Test Engineer
focus:
  - API automation
  - Business-scenario regression
  - Failure analysis with evidence
building: HALink — AI-assisted API automation platform
motto: 分享好玩好用，让技术简化生活
```

## 🧪 我在做什么

我是 Halen，一名测试工程师，目前独立开发 **[HALink](https://halink.openqa.eu.org/)** —— 一个 AI 接口自动化平台。

我想解决的不是“再多写几个用例”，而是把接口测试里最耗人的部分交给工具：重复配置、人工核验、回归执行、失败定位和用例维护。让开发与测试把时间花在真正重要的事情上——**验证业务行为是否正确**。

## 🚀 HALink · AI 接口自动化平台

> **Human + AI，人与 AI 协作。**  
> 从业务场景搭建到回归执行，再到失败分析与用例维护，把接口自动化串成完整流程。

```mermaid
flowchart LR
    A["业务场景编排"] --> B["HTTP / WebSocket 执行"]
    B --> C["数据库与缓存核验"]
    C --> D["多节点并行回归"]
    D --> E["步骤证据分析"]
    E --> F["用例维护与修复草稿"]
    F -.-> A
```

| 环节 | HALink 能做什么 |
| --- | --- |
| **场景编排** | AI 辅助编排业务场景，减少重复配置 |
| **执行验证** | 验证 HTTP 与 WebSocket 业务流程，核验数据库与缓存状态 |
| **回归分析** | 多节点并行回归，结合步骤证据分析批次失败原因 |
| **持续维护** | 接口变更后生成修复草稿，辅助更新用例 |

支持私有部署与多节点横向扩展。

**[了解 HALink ↗](https://halink.openqa.eu.org/)** · 欢迎交流接口自动化实践与使用反馈。

## ✅ 我的测试观

- **证据优先**：失败要能定位到步骤、请求和状态，而不是只留一句“用例挂了”。
- **业务流程优先**：单个接口返回 200，不等于业务真的走通了。
- **回归要可重复**：能稳定复跑、并行执行，结果才有参考价值。
- **用例要可维护**：接口会变，测试资产不该每次变更就推倒重来。

## 🛠️ Toolbox

| 方向 | 工具与技术 |
| --- | --- |
| **测试与自动化** | API Testing · HTTP / WebSocket · 场景编排 · 并行回归 · 失败分析 |
| **语言** | Python · Java · Shell |
| **工程与部署** | Docker · Linux · Git · 私有部署 · 多节点扩展 |
| **网络与 Homelab** | sing-box · Hysteria2 · Stash · DNS · ESXi · NAS |

## 🔭 探索方向

- **AI & Automation** — 持续打磨 HALink，探索 AI 与接口自动化测试的协作方式。
- **Networking** — 折腾代理工具链与 DNS，让网络体验更稳定、更可控。
- **Python & Quant** — 用 Python 探索量化研究，编写解决实际问题的小工具。
- **Homelab** — 记录 NAS、虚拟化与家庭网络的搭建、配置和使用心得。

## ✍️ 实践记录

写下走过的弯路，也留下可以复用的方法。

| 文章 | 主题 |
| --- | --- |
| [网络是怎样连接的？](https://www.cnblogs.com/hhls1021/p/wang-luo-shi-zen-yang-lian-jie-de.html) | 网络原理 |
| [ESXi 挂载连接移动硬盘或 U 盘](https://www.cnblogs.com/hhls1021/p/esxi-gua-zai-lian-jie-yi-dong-ying-pan-huo-u-pan.html) | 虚拟化实践 |

[更多技术笔记 ↗](https://www.cnblogs.com/hhls1021/) · [数据结构与算法实验 ↗](https://github.com/hhls/experimental-report)

<details>
<summary>🖥️ <code>$ ./halen --easter-egg</code>（点开有彩蛋）</summary>

```console
$ whoami
halen — test engineer, bug hunter

$ curl -s https://halink.openqa.eu.org/health
{"status": "ok", "coffee": "required"}

$ pytest tests/life -q
....................  [100%]
20 passed in 0.42s — ship it 🚀
```

</details>

---

<div align="center">

**Build a little. Test a little. Share a little.**

</div>
