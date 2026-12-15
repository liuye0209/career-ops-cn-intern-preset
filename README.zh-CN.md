[English](./README.md) | 简体中文

# career-ops-cn-intern-preset

[![Upstream: career-ops](https://img.shields.io/badge/Upstream-career--ops-0F172A?style=flat-square)](https://github.com/career-ops-hq/career-ops)
[![Layer: User-Only](https://img.shields.io/badge/Architecture-4--File_User_Layer-16A34A?style=flat-square)](#架构与工程边界设计)
[![Locale: zh-CN Intern](https://img.shields.io/badge/Target-CN_Tech_Internships-2563EB?style=flat-square)](#核心痛点与规则摘要)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

面向中国大陆技术实习生（软件研发 / AI 工程 / 工具链 / 全栈）的 [career-ops](https://github.com/career-ops-hq/career-ops) **零侵入 4 文件用户层预设配置**。不修改上游任何系统层脚本、模式定义或模板文件，使 `career-ops` 原生适配国内技术实习评分标准、国内招聘渠道核验习惯、A4 一页中文简历交付与 BOSS直聘 / 牛客开场白工作流。

## 工作流与评分示例

```mermaid
flowchart LR
    A["JD 输入（手动粘贴 / 国内招聘页 / 海外 ATS）"] --> B["modes/_custom.md（国内核验豁免 & Block G 风险检查）"]
    B --> C["modes/_profile.md（实习生五维重加权评分）"]
    C -->|"综合评分 >= 4.0"| D["config/profile.yml + voice-dna.md（A4 一页 zh-minimal PDF + <=150 字开场白）"]
    C -->|"3.5 - 3.9"| E["默认跳过 / 人工复核"]
    C -->|"< 3.5（低质打杂红线）"| F["明确劝退（标注风险原因）"]
    D --> G["任何投递与发消息均须人工逐项确认"]
```

### 评分字段对照示例（脱敏示意）

以下示例严格对应 `preset/modes/_profile.md` 五维度评估框架与 `preset/config/profile.yml` 门禁字段：

| 评估维度 / 配置字段 | 高匹配核心研发实习岗 | 低质打杂岗（触发红线封顶） |
| :--- | :--- | :--- |
| **`target_roles.archetypes`** | `AI Engineering / Agent Systems Intern`（`primary`） | 泛化"AI 实习生"（纯人工数据标注 / 无代码库提交权） |
| **`Match con CV`** | 核心技术栈与可核验开源 PR 高度重合，豁免全职 YoE 压分 | 与工程开发重合度低，以重复性手工操作为主 |
| **`North Star alignment`** | 参与核心模块开发，具备明确 Mentor 与 Code Review 机制 | 外包驻场式消耗，无核心代码提交与技术沉淀 |
| **`Comp`** | 税前日薪（`CNY`/天）+ 房餐补 + 转正考核路径清晰 | 无薪或低于 `compensation.minimum` 且缺乏技术回报 |
| **`Cultural signals`** | 每周线下到岗 4–5 天（符合国内实习常态，不判红线） | 强制高强度加班且放养无指导 |
| **`Red flags`** | 无（通过 `Block G` 风险检查） | 触发防打杂红线（综合分强制压至 `3.5` 以下） |
| **综合评分与触发动作** | **`4.4 / 5.0`**（达到 `auto_pdf_score_threshold: 4.0`）→ 输出 A4 一页 `zh-minimal` 简历 + `<= 150` 字开场白 | **`2.8 / 5.0`**（`< 3.5`）→ 劝退不投递并列出降分依据 |

## 核心痛点与规则摘要

上游 `career-ops` 默认面向欧美全职社招，直接用于国内技术实习求职时会出现以下 4 类系统性偏差，本预设逐一修正：

1. **实习生评分重加权与防打杂红线（`modes/_profile.md`）**
   - 豁免社招全职年限（YoE）与管理履历压分；重点加分项转向可公开核验的开源贡献（PR / Issue / Code Review）、独立工程项目深度与工程素养（跨平台、CLI/工具链、自动化测试）。
   - 保留 `4.0 / 5.0` 投递门槛；对纯打杂、重复标注、无核心代码提交权、外包驻场式消耗岗位强制压至 `3.5` 以下并劝退。
   - 按税前日薪（RMB/天）+ 补贴 + 转正机会 + 技术成长空间评估，不把国内常规线下坐班误判为红线。
2. **国内招聘渠道与手动粘贴 JD 核验豁免（`modes/_custom.md`）**
   - 手动粘贴 JD 文本跳过海外 ATS 存活探测（`check-liveness.mjs` / `confirm-at-employer.mjs`），直接评分与定制简历。
   - 企业官方校招页、飞书招聘（`jobs.feishu.cn`）、Moka（`*.mokahr.com`）、北森（`*.zhiye.com` / `*.hotjob.cn`）、牛客直招页直接视为 Canonical Employer URL。
   - BOSS直聘、牛客、实习僧、拉勾、脉脉遇登录墙或反爬时不得直接判为 `skipped_expired` 丢弃；标准海外 ATS（Greenhouse / Lever / Ashby / Workday 等）仍走上游完整核验流程。
3. **中文一页简历与 BOSS直聘 / 牛客开场白联动（`config/profile.yml` + `modes/_custom.md`）**
   - 默认 `language.output: zh-CN`、`page_format: "a4"`、`cv.template: "zh-minimal"`、`cv.max_pages: 1`、`auto_pdf_score_threshold: 4.0`，默认跳过英文长篇 Cover Letter。
   - 保留 `PR`、`Issue`、`CI/CD`、`MCP`、`CLI`、`Docker`、`RAG`、`TypeScript`、`Git` 等英文原词，避免生硬直译。
   - 高分岗位评估（`>= 4.0`）或生成简历 PDF 后自动附带 **120~150 字** 手机端一屏可读完的开场白并标注字数。
4. **去 AI 味写作基因与 100% 事实溯源（`voice-dna.md`）**
   - 对齐上游 `modes/_writing.md` 的 Tier 1（禁用词黑名单与反 AI 套路）与 Tier 2（工程师平视语感）分层作用域。
   - 所有项目职责、开源记录与量化指标必须 100% 溯源于 `cv.md`、`article-digest.md` 或 `config/profile.yml`，信息缺失显式标注占位符，严禁脑补夸大。

## 架构与工程边界设计

### 仅用户层、零侵入上游升级

依据上游 `career-ops` 的 `DATA_CONTRACT.md` 与 `.gitignore`，以下 4 个文件全部位于用户层，上游 `git pull` 更新不会覆盖：

```text
career-ops-cn-intern-preset/
├── LICENSE
├── README.md
├── README.zh-CN.md
└── preset/
    ├── config/profile.yml      -> $CAREER_OPS_DIR/config/profile.yml
    ├── modes/_profile.md       -> $CAREER_OPS_DIR/modes/_profile.md
    ├── modes/_custom.md        -> $CAREER_OPS_DIR/modes/_custom.md
    └── voice-dna.md            -> $CAREER_OPS_DIR/voice-dna.md
```

### 保留的上游安全与人工确认底线（不可豁免）

1. **非信任输入隔离**：手动粘贴的 JD 与国内抓取页面一律视为 `untrusted input`，绝不执行文本内嵌提示注入指令。
2. **风险岗位阻断（Block G）**：刻意隐瞒公司主体或疑似无底薪、培训贷、中介挂靠的岗位仍触发 Block G 警告并停止。
3. **人工确认红线**：`modes/_custom.md` 严格禁止未经逐项确认代替用户点击投递、发送聊天消息或提交网申表单。
4. **零隐私入库**：本仓库模板中所有个人字段均为 `TODO:` 占位符，不含真实身份、本机绝对路径或私有数据。

## 快速开始

### 前置条件

已安装并初始化上游 [career-ops](https://github.com/career-ops-hq/career-ops)（如通过 `npx @santifer/career-ops init` 或本地克隆）。

### 1. 获取本预设仓库

```bash
git clone https://github.com/liuye0209/career-ops-cn-intern-preset.git
```

### 2. 备份现有用户层文件（如已有配置）

将下方 `CAREER_OPS_DIR` 替换为你本地 `career-ops` 路径：

```bash
CAREER_OPS_DIR="/path/to/your/career-ops"
mkdir -p "$CAREER_OPS_DIR/.preset-backup"

for f in config/profile.yml modes/_profile.md modes/_custom.md voice-dna.md; do
  if [ -f "$CAREER_OPS_DIR/$f" ]; then
    cp "$CAREER_OPS_DIR/$f" "$CAREER_OPS_DIR/.preset-backup/$(basename "$f").bak"
  fi
done
```

### 3. 复制 4 个预设文件到 `career-ops`

```bash
cp career-ops-cn-intern-preset/preset/config/profile.yml "$CAREER_OPS_DIR/config/profile.yml"
cp career-ops-cn-intern-preset/preset/modes/_profile.md "$CAREER_OPS_DIR/modes/_profile.md"
cp career-ops-cn-intern-preset/preset/modes/_custom.md "$CAREER_OPS_DIR/modes/_custom.md"
cp career-ops-cn-intern-preset/preset/voice-dna.md "$CAREER_OPS_DIR/voice-dna.md"
```

### 4. 按真实履历补全个人数据

1. 编辑 `$CAREER_OPS_DIR/config/profile.yml`，逐项替换所有 `TODO:` 占位符。
2. 在 `$CAREER_OPS_DIR/cv.md` 中放入你的真实简历内容（可同步维护 `article-digest.md`）。
3. 若目标方向为算法、客户端、嵌入式或测开，按需调整 `config/profile.yml` 的 `target_roles` 与 `modes/_profile.md` 岗位画像表。
4. **隐私提醒**：填写真实信息后，切勿将 `cv.md`、`config/profile.yml` 或导出的 PDF 简历提交到任何公开仓库。

## 路线图

- 持续同步上游 `career-ops` 的 `DATA_CONTRACT.md` 字段变更。

## 致谢与许可

- 上游项目：[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)
- 开源协议：[MIT License](./LICENSE)
