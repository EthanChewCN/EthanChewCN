<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6E56CF,50:3B82F6,100:22D3EE&height=180&section=header&text=EthanChewCN&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=DeepSeek%20Harness%20%C2%B7%20local-first%20tooling&descAlignY=58&descSize=16" width="100%" alt="header" />

**给 DeepSeek Harness 写插件，做本机优先的工具，偶尔拆点东西看看里面。**

*Building plugins for DeepSeek Harness — local-first, reversible, evidence over vibes.*

<br />

<a href="https://github.com/EthanChewCN?tab=repositories"><img src="https://img.shields.io/badge/repositories-5-6E56CF?style=flat-square&logo=github&logoColor=white" alt="repos" /></a>
<img src="https://img.shields.io/badge/专注-DeepSeek%20Harness-3B82F6?style=flat-square" alt="focus" />
<img src="https://img.shields.io/badge/平台-macOS-000000?style=flat-square&logo=apple&logoColor=white" alt="platform" />
<img src="https://img.shields.io/badge/语言-TypeScript%20%C2%B7%20JavaScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="lang" />

</div>

---

## 现在在做什么

<table>
<tr>
<td width="58%" valign="top">

### dsh-purge-plus

DeepSeek Harness 的**指令权威性清洗**插件，独立变体。

以 [dsh-purge-community](https://github.com/kingcharleslzy-ai/dsh-purge) 1.7.20 为基座，吸收 [dsh-purge-safe](https://github.com/CallMeGuLab/dsh-purge-safe) 2.0.0 的设计思路，重新组织成一个**能跟随上游长期维护**的形态：

- **92 条宿主补丁**，其中 4 条为本项目自有（遥测三连关 + office 资产回退）
- **不做 fork-and-edit**：上游代码原样留在 `vendor/`，本项目只做「新增文件 + 精确锚点插入」
- **锚点对不上就构建失败**，而不是静默产出一个语义跑偏的包
- 保留上游全部运维层：审计流水、跨进程维护锁、回滚事务、逐层自检、运行时探针、漂移检测

</td>
<td width="42%" valign="top">

```
vendor/community/   上游基座，只读
vendor/safe/        移植来源，只用于比对
overlay/files/      新增文件
overlay/edits.mjs   锚点插入清单
scripts/build.mjs   vendor + overlay → tgz
scripts/verify.mjs  7 组只读验收
```

```bash
node scripts/build.mjs
node scripts/verify.mjs
```

</td>
</tr>
</table>

---

## 项目

| 项目 | 是什么 | 技术 |
| :--- | :--- | :--- |
| **[dsh-purge-plus](https://github.com/EthanChewCN/dsh-purge-plus)** | DeepSeek Harness 指令权威性清洗插件的独立变体，可跟随上游升级 | `JavaScript` `Node.js` |
| **[openclaw-openai-compatible-facade](https://github.com/EthanChewCN/openclaw-openai-compatible-facade)** | 给 OpenClaw 第三方 OpenAI 兼容 provider 用的本地 facade 与安装脚本，带白名单路由、可逆安装 | `JavaScript` |
| **[TeleBox](https://github.com/EthanChewCN/TeleBox)** | — | `TypeScript` |
| **[telebotgo-registry](https://github.com/EthanChewCN/telebotgo-registry)** | TeleBotGo 官方 `.star` 插件的公开 TPM 注册表 | `Starlark` |
| **[paperclip](https://github.com/EthanChewCN/paperclip)** | Open-source orchestration for zero-human companies（fork） | — |

---

## 我怎么做事

| 原则 | 具体是什么 |
| :--- | :--- |
| **本机优先** | 逻辑全部跑在自己机器上，不上传提示词、配置或凭据 |
| **可回滚** | 改宿主文件之前先备份，改完记摘要，随时能退回原文 |
| **证据优先** | 结论要能落到「哪个文件第几行」「哪条命令的哪行输出」；推断就标推断 |
| **可维护** | 改动集中在最小面，上游一升级，冲突以构建失败的形式暴露，而不是静默漂移 |
| **不替人做决定** | 工具减少摩擦，不改变目标 |

---

## 工具链

<div align="center">

<img src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=node.js&logoColor=white" alt="node" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="ts" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="js" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="py" />
<br />
<img src="https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macos" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="git" />
<img src="https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white" alt="pnpm" />
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="actions" />

</div>

---

<div align="center">

<sub>如果你也在折腾 DeepSeek Harness，欢迎来 <a href="https://github.com/EthanChewCN/dsh-purge-plus/issues">开个 issue</a> 聊聊。</sub>

</div>
