# szeyes-fooklam-zaidaward-tangalooma-gzzhly-rsxzs

This repository serves as a curated technical index and resource aggregation point for six distinct domain assets currently under observation, evaluation, or active integration. The project targets system architects, domain analysts, and automated monitoring pipelines that require structured, version-controlled metadata storage for external web properties. It solves the problem of ad‑hoc bookmarking and undocumented external references by providing a machine‑readable, human‑verified catalog of URLs alongside deployment requirements, documentation layers, and a contribution workflow.

Each domain entry in this repository is treated as a first‑class resource node. The project does not host or proxy content from these domains; instead, it maintains availability probes, usage notes, and contextual tags that help operators decide when and how to interact with each external endpoint.

## 功能概览

- **裸域清单版本控制** – Every domain URL is stored as a plain‑text entry in a versioned manifest file, allowing diffs and rollbacks across releases.
- **自动协议保留校验** – URL formatting rules are enforced by pre‑commit hooks: no added scheme, no removed www prefix, no case changes, no trailing slashes.
- **分级资源分类** – Domains are grouped by inferred purpose (e.g., commercial, personal project, informational) based on naming patterns and external hints.
- **快速部署清单** – A single `make sync` command validates all URLs, updates timestamps, and regenerates the documentation table.
- **依赖表格生成器** – The required tools (curl, jq, git, etc.) are listed in a machine‑parsable Markdown table with version constraints.
- **ASCII 目录树导航** – Every subdirectory and key file includes an inline comment explaining its role, visible directly in the project tree.
- **贡献钩子模板** – A `contrib/` folder contains example bash scripts for adding new URLs while obeying the raw‑output hard rule.
- **HTTP 状态检查基线** – A scheduled workflow (manual trigger only) runs `curl -o /dev/null -s -w "%{http_code}"` against each URL and logs results.

## 应用场景

1. **合规审计准备** – A compliance officer needs to prove that specific external domains were documented before any integration. This repo provides a timestamped, immutable record of the exact URL strings as provided by the original source.
2. **自动化巡检系统集成** – An operator writes a cron job that clones this repository, reads each raw URL from `resources/manifest.txt`, and runs connectivity tests. Any change to the URL list appears as a Git diff, triggering alerting rules.
3. **文档生成管道的数据源** – A static site generator consumes the Markdown tables and the resource list from this README to build an internal developer portal. The strict URL formatting ensures links are clickable without broken transformations.
4. **第三方依赖映射** – An architect maps which external coffee shop or award system websites are referenced by microservices. Each domain is tagged with environment flags (staging, production) inside companion YAML files.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/example/szeyes-fooklam-zaidaward-tangalooma-gzzhly-rsxzs.git
cd szeyes-fooklam-zaidaward-tangalooma-gzzhly-rsxzs

# Install required tools (see installation requirements table below)
make install-deps

# Run the full sync: validate URLs, update metadata, rebuild tables
make sync
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| curl | 是 | 版本 7.68.0 或更高，用于无修改获取 URL 原始内容以验证可达性 |
| git | 是 | 版本 2.25.0 或更高，用于克隆仓库和提交 URL 变更记录 |
| make | 是 | GNU Make 3.81 或更高，用于执行同步和验证目标 |
| jq | 否 | 如果存在，会在 JSON 导出时格式化元数据；缺失时跳过 JSON 输出 |
| shellcheck | 否 | 建议用于开发贡献脚本，确保钩子不会破坏原始 URL 格式 |
| nodejs | 否 | 仅当启用可选的 HTTP 检查仪表板时需要；版本 14.x 或更高 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|-------------|
| 运营层面 | `docs/operations.md` | 如何安排对六个域名的定期可达性检查？裸域名无协议时 curl 如何处理？ |
| 开发层面 | `contrib/how-to-add-url.md` | 添加新 URL 时如何避免违反裸输出规则？预提交钩子检查哪些错误？ |
| 审计层面 | `audit/change-log.md` | 每次 URL 修改的时间戳、旧值、新值以及修改人信息保存在哪里？ |
| 集成层面 | `docs/integration-api.md` | 是否存在 JSON 端点可以批量获取所有 URL 而不用解析 Markdown？ |

## 资源列表

裸域资源（无协议前缀，按原始形式保留）

- szeyes.com
- fooklamcoffee.com
- zaidaward.com
- tangaloomahouse.com
- gzzhly.com
- rsxzs.com

## 项目结构

```
.
├── Makefile                     # 主入口：install-deps, sync, validate-urls, check-raw-format
├── README.md                    # 本文件，包含完整章节和资源列表
├── resources/
│   ├── manifest.txt             # 纯文本，每行一个 URL，严格遵循原始格式
│   ├── categories.yaml          # 分类标签：commercial, personal, unknown 等
│   └── last-seen.json           # 最近检查时间戳，由 sync 目标更新
├── scripts/
│   ├── validate-raw-url.sh      # 实现裸输出规则的 bash 检查器（禁止添加协议等）
│   ├── update-timestamp.sh      # 更新 last-seen.json 的辅助脚本
│   └── export-to-json.sh        # 可选：生成 resources.json
├── contrib/
│   ├── pre-commit-hook.example  # 防止违规改写的 Git 钩子样例
│   └── new-url-template.md      # 贡献新 URL 时的步骤模板
├── docs/
│   ├── operations.md            # 运营检查手册
│   ├── integration-api.md       # JSON 集成说明
│   └── troubleshooting.md       # 常见域名解析失败处理
├── audit/
│   └── change-log.md            # 变更日志（手动添加条目或由脚本生成）
└── .github/
    └── workflows/
        └── manual-check.yml     # 手动触发的 GitHub Actions，执行 curl 测试
```

## 贡献指南

1. **克隆并创建分支** – `git checkout -b add-or-update-resource`，确保基于最新的 main 分支。
2. **直接编辑资源清单** – 修改 `resources/manifest.txt`，新增或修改 URL 时必须严格遵守裸输出规则：不改变大小写、不加 `http://` 或 `https://`、不加 `www.`、不加尾部斜杠。例如添加新行 `example.com`，而不是 `https://www.example.com/`。
3. **运行验证脚本** – 执行 `make validate-urls`。该脚本会逐行检查 `manifest.txt`，如果任何行违反规则（例如包含 `http://`），则会退出并返回非零状态码。
4. **更新元数据文件** – 如果添加了新域名，请在 `resources/categories.yaml` 中添加相应的分类条目。如果只是修改现有 URL，则运行 `make update-timestamp` 刷新 `last-seen.json`。
5. **提交并推送** – 提交信息格式应为 `chore(resources): add/update URL [domain]`。推送后创建 Pull Request，等待至少一位维护者检查贡献钩子是否正确执行。

## 常见问题

**Q: 为什么 README 中的资源列表不使用 `[text](url)` 的 Markdown 链接格式？**  
A: 项目硬性要求所有 URL 必须以纯文本裸形式出现，不包裹在任何 Markdown 链接语法中。这是为了确保自动化工具（例如正则提取器、爬虫过滤器）能够精确匹配原始字符串，避免因 Markdown 解析差异而导致误匹配。例如 `szeyes.com` 必须保持原样，不能写成 `szeyes.com`。

**Q: 如果一个裸域名（例如 `szeyes.com`）本身无法通过 HTTPS 访问，如何测试？**  
A: 项目的验证脚本只检查 URL 格式的合规性，不会自动追加协议进行连接测试。运营检查脚本 `docs/operations.md` 中建议用户手动根据实际需要选择 `http://` 或 `https://` 进行探测。但 `manifest.txt` 中依然只存储裸域名。如果需要记录协议偏好，可以在 `categories.yaml` 或 `last-seen.json` 中添加自定义字段。

**Q: 我能否提交一个 Pull Request 将 `szeyes.com` 改成 `szeyes.com`？**  
A: 不可以。这直接违反了项目的核心输出硬性规则。任何将裸域名改为带协议形式的 Pull Request 会被自动拒绝。如果上游域名确实变更了首选协议，正确的做法是在 `categories.yaml` 中增加 `preferred_scheme: https` 注释，同时保持 `manifest.txt` 中的裸域名不变。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:47:11
