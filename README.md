# Headplane 汉化助手（@yjwffgsfm/headplane-zh-cn）

> 给维护 Headplane 简体中文界面的用户：把扫描英文、查术语、生成译文、精确替换、复查残留和同步测试断言串成一套可控流程，默认只出 diff，确认后才写入。

插件提供两个模型工具，并在宿主有 skills 服务时注册 `headplane-zh-cn` 技能。它负责改你本地检出的 Headplane 源码，不代替提交、推送或发布。

## 功能

| 工具 | 能力 |
| --- | --- |
| `headplane_zh_cn`（只读） | `probe` 确认检出、版本与 i18n 状态；`scan` 按模块列待翻文案和危险串；`suggest` 按术语表生成条目；`verify` 检查残留英文、中文文风、禁用译法和测试断言；`diff` 对比两个版本；`terms` 查术语；`handbook` 读手册。 |
| `headplane_zh_cn_apply`（可写） | 按字面精确替换，默认 dry-run；写前备份并记 journal，可按 SHA-256 `restore`；`sync-tests` 把 journal 里记录过的替换同步到 `tests/`。 |

内置中文术语表、保留英文专名、禁用译法、危险串和模块归属；扫描结果会区分该翻译的显示文案与不能乱改的比较上下文。

## 安装与要求

- 面向 DSH `0.3.x`，使用宿主的 `tools`、`cordis`、`schemastery` 服务；纯 JavaScript，无运行时依赖或构建步骤。
- 在 DSH「插件 → 发现」安装 `@yjwffgsfm/headplane-zh-cn`，或在「插件 → 添加插件」粘贴：

```text
https://github.com/yjwffgsfm/headplane-zh-cn
```

安装后新开会话即可看到两个工具与技能。插件详情页带一张功能预览图；不启用插件也能查看。

## 使用

### 先看，不改

```text
headplane_zh_cn(action="probe", root="D:\src\headplane")
headplane_zh_cn(action="scan", root="D:\src\headplane", mode="hotspots")
headplane_zh_cn(action="terms", term="Auth key", context="app/routes/settings")
headplane_zh_cn(action="suggest", root="D:\src\headplane", mode="hotspots")
headplane_zh_cn(action="verify", root="D:\src\headplane")
```

`root` 默认可从会话工作目录带入，也可以像上面一样显式指定。`probe` 先确认版本和 i18n 情况；`scan` 的结果按模块分组；`suggest` 提供条目草稿；`verify` 检查残留英文、文风、危险串、被断言的文案和截图选择器。

### 审阅 diff，再写入

```text
headplane_zh_cn_apply(root="D:\src\headplane", entries=[
  { file: "app/routes/machines/overview.tsx", find: "Last seen", replace: "最后在线" }
])
```

不带 `write` 只返回 diff。确认无误后追加 `write: true` 写入；写入前会再次核对文件内容与修改时间，有外部改动就拒绝覆盖。结果返回 `journalPath`，需要撤销时：

```text
headplane_zh_cn_apply(action="restore", journal="<journalPath>", write=true)
```

测试或截图选择器引用了同一批文案时，可把 journal 里记录过的原文同步改到 `tests/`：

```text
headplane_zh_cn_apply(action="sync-tests", journal="<journalPath>", write=true)
```

`sync-tests` 只替换 journal 记录过的 `find`，范围限定 `tests/`，仍会备份并记 journal。

## 配置

可在 Profile 的 `cordis.patch.yml` 覆盖本插件行，例如：

```yaml
- id: headplane-zh-cn
  name: '@yjwffgsfm/headplane-zh-cn'
  config:
    reportDir: D:\reports\headplane-i18n
    maxFindings: 500
    glossaryPath: ''
    userRulesPath: ''
    registerSkill: true
```

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `reportDir` | `%USERPROFILE%\.dsh\headplane-zh-cn` | 报告、备份与 journal 落盘目录，也可用环境变量 `HEADPLANE_ZH_CN_REPORT_DIR` 覆盖；不会写进被汉化仓库。 |
| `maxFindings` | `500` | 工具输出里最多返回多少条明细；报告文件始终全量。 |
| `glossaryPath` | 空 | 可选自定义术语 JSON，覆盖或扩展内置术语表。 |
| `userRulesPath` | 空 | 可选自定义规则 JSON，扩展白名单、保护路径和危险串。 |
| `registerSkill` | `true` | 是否注册 `headplane-zh-cn` 技能。 |

## 数据与安全边界

- **写盘范围**：只写 `root/app/` 下文件；`docs/`、`cmd/`、`internal/`、`.github/`、`scripts/`、`tests/harness/`、`app/server/config/`、`app/server/hp-agent.ts`、`app/server/oidc/provider.ts` 等受保护路径拒写。
- **防误改**：根到目标路径中出现符号链接即拒绝；生成计划后磁盘内容或 mtime/size 有变化即拒绝覆盖；`find` 必须字面命中，默认只能唯一命中一次，多次命中要显式声明 `count`。多行查找按实际换行风格 CRLF/LF 归一，写入保留原换行与 BOM。
- **危险串保护**：只在显示层自动放行；比较上下文（`value:`、`===`、`.includes(` 等）即使字面命中也会拒绝，需要 `allowHazard` 显式放行。译文改变括号或 JSX 结构的括号平衡时还需要 `allowStructuralChange`。
- **备份与回滚**：写入前备份并记录 journal，路径和报告都在 `reportDir`，不污染目标仓库；`restore` 只接受 `root/app/` 内且位于备份目录的条目，并校验 SHA-256。
- **数据与网络**：术语、规则、保护路径、危险串与手册都随包内置，也可增加本地 JSON；插件本身不调用模型或外部网络，不会上传源码、译文或报告。报告里可能含源码片段，分享前请自行检查。

更多规则见 [执行手册](docs/playbook.md) 与 [汉化手册](docs/handbook.zh-CN.md)。

## 已知限制

- 静态扫描与术语建议是辅助，不会自动判断所有语境；新模块、专名或代码引用可能误报或漏报，最终需人工审阅 diff 与 `verify` 结果。
- 只处理 `root/app/` 内受支持的文本替换；服务端保护文件、二进制资源和未纳入规则的新文件类型不会自动改。
- 插件不执行 git commit/push，也不生成或更新截图基线；`sync-tests` 只同步 journal 中已记录的替换。
- 工具输出明细受 `maxFindings` 限制，完整明细在报告文件；内置术语与规则更新后效果会变化，应配合仓库版本与 `verify` 核对。

## 开发与测试

```sh
node test/selftest.mjs
node test/integration.mjs
```

自测不依赖正在运行的 DSH，`test/stubs/dsh-tools` 提供 schema 校验桩；`selftest.mjs` 覆盖扫描、术语、补丁、写入守卫、备份回滚与 sync-tests。设置 `HP_USE_REAL_DSH_TOOLS=1` 可让集成测试改用宿主真实 `@deepseek-ai/dsh-tools`。核心文件位于 `lib/`，规则与资料在 `data/`、`docs/`，预览图在 `docs/preview.svg`。

## 许可与反馈

本项目使用 MIT 许可。问题反馈：[GitHub Issues](https://github.com/yjwffgsfm/headplane-zh-cn/issues)。
