# dsh-workbench

DeepSeek Harness（DSH）插件与工具的存放处。

## 现状

**脚手架阶段**，暂无可用插件。第一个候选是任务看板相关能力，正在做本地评估（见 `docs/evaluation-notes.md` 的公开摘要）。

## 计划中的内容

| 目录 | 用途 |
|---|---|
| `packages/` | 插件源码（每个插件一个子目录，各自带 `package.json` 与 `cordis.patch.yml`） |
| `docs/` | 公开文档：安装、配置、兼容性说明 |
| `scripts/` | 构建、校验、发布脚本 |

## 安装方式（规划）

插件将以 npm 包形式发布，通过 DSH 的插件管理安装：

```bash
dsh plugin add <package-name>
```

或在设置 → 插件里从市场安装。

## 兼容性

目标 DSH 版本：`^0.2.2-rc.1`（本机验证基线 `0.2.2-rc.5`）。

> 注意：`engines.dsh` 必须写范围。精确版本会导致新版本 DSH 静默丢弃 bundle。

## 不包含

- 任何 API 密钥、凭据文件；
- 个人数据、会话记录、工作区内容；
- 内部项目文档。

## 许可

MIT，见 [LICENSE](LICENSE)。
