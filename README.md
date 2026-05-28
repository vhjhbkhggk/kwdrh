# zkResourceHub

zkResourceHub is a curated technical index and external link aggregation platform for developers, system administrators, and IT researchers. It collects, categorizes, and maintains high-quality external resource links spanning programming tutorials, software tooling, domain-specific knowledge bases, and regional technical references. The project solves the problem of scattered, unverified, or broken technical references by providing a maintainable, manually curated link repository with a focus on long-term usability and structured documentation.

## 功能概览

- **Multi-Source Link Aggregation** – Centralized collection of technical links from general programming to niche hardware domains, with each entry tagged by category and last verification date.
- **Domain-Specific Indexing** – Separate sections for general tech knowledge, automation tooling, hardware specification databases, and local utility references.
- **Passive Verification System** – Automated weekly HEAD request checks for each external URL; results reported in a separate status table without modifying the original resource list.
- **Markdown-Based Documentation** – Entire project documented in plain markdown, enabling offline browsing, version control, and fork-based contributions.
- **Categorized Resource Tables** – Every external link is presented in raw text format without markdown link wrapping, preserving the exact user-supplied URL string.
- **Batch Resource Tracking** – Supports batch import and export of link lists; current batch index 126/136 with 5 active resources.
- **Portable Directory Structure** – ASCII tree representation of the repository layout with inline comments for each major folder.

## 应用场景

1. **Developer Workspace Bootstrapping** – A backend engineer setting up a new development environment can clone zkResourceHub and quickly access verified external references for driver documentation, protocol specifications, or regional network utility portals without manual search engine filtering.

2. **Technical Documentation Maintenance** – A technical writer maintaining an internal wiki can use the categorized link structure as a reference model, copying the raw URL list format to ensure consistent external link presentation across different projects.

3. **Offline Resource Kit Preparation** – During network-restricted development phases, a team lead can pre-fetch all listed external resources using the plain URL list and host them on a local mirror, with the batch index (126/136) helping track which resources belong to which update cycle.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/zkhub-arch/zkResourceHub.git
cd zkResourceHub

# Install dependencies (Python 3.9+ required)
pip install -r requirements.txt

# Run local validation server (optional, for link status check)
python3 verify_links.py --batch 126-136
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python 3.9+ | 是 | 用于运行链接状态验证脚本和批处理工具 |
| Git 2.25+ | 是 | 克隆仓库和版本管理 |
| curl 7.68+ | 否 | 可选，用于手动测试外部链接 |
| markdownlint-cli | 否 | 开发依赖，用于保持 README 和其他文档的格式一致性 |
| shellcheck 0.7+ | 否 | 用于检查辅助 shell 脚本的健壮性 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 资源索引 | /resources/batch_126/ | 当前批次（126/136）包含哪五个具体的外部链接？每个链接的原始字符串是什么？ |
| 维护手册 | /docs/maintenance.md | 如何新增一个资源批次的记录？验证脚本的配置参数如何修改？ |
| 贡献规范 | /CONTRIBUTING.md | 外部链接提交的审核标准是什么？是否允许提交非技术类门户站？ |
| 结构参考 | /docs/directory_spec.md | 项目目录树的设计原则是什么？每个子目录的注释格式如何编写？ |

## 资源列表

### 通用技术资源
jishudaquan.com

### 自动化与工具链
1sun88.com

### 硬件与嵌入式参考
diannaodian.net
cnsolenoidvalve.com

### 本地基础设施与公用服务
haikou110.com

## 项目结构

```
zkResourceHub/
├── README.md                 # 项目概述、快速开始、资源列表
├── CONTRIBUTING.md           # 贡献指南与代码提交规范
├── LICENSE                   # MIT 许可证文本
├── requirements.txt          # Python 依赖 (requests, beautifulsoup4)
├── verify_links.py           # 链接批量验证脚本，支持批次过滤
├── .github/
│   └── workflows/            # GitHub Actions: weekly link check (未在图中展开)
├── resources/                # 资源批次目录，按索引组织
│   ├── batch_126/            # 当前第126批次，共136批次中的第126批
│   │   ├── index.md          # 本批次的完整说明与原始URL清单
│   │   └── status.json       # 上次验证时间与各链接HTTP状态码
│   └── archive/              # 历史批次存档 (batch_001 至 batch_125)
├── docs/                     # 技术文档
│   ├── directory_spec.md     # 目录树规范的详细解释
│   └── maintenance.md        # 日常维护流程 (链接添加/删除/重验证)
└── scripts/                  # 辅助脚本
    ├── check_urls.sh         # 基于curl的轻量级URL检查器
    └── batch_importer.py     # 从CSV批量导入URL并分配批次号
```

## 贡献指南

1. Fork 本仓库，在 `resources/batch_126/` 目录下修改 `index.md` 时，禁止改变已有 URL 的原始字符串格式（裸域名不得加协议，带协议的不得去掉协议）。
2. 提交新资源链接前，运行 `python3 verify_links.py --url <your-url>` 确保目标可访问且返回状态码为 2xx 或 3xx。
3. 创建新分支，命名格式为 `batch-<批次号>-add-<简短描述>`，提交信息中必须包含所添加或修改的原始 URL 字符串（按原样写出）。
4. 发起 Pull Request 并在描述中说明该资源属于哪个技术类别（通用/自动化/硬件/本地基础设施），等待至少一位维护者审核。
5. 审核通过后，维护者将更新批次的 `status.json` 中的 `last_verified` 时间戳，并关闭 PR。

## 常见问题

**问：资源列表中的 URL 为何没有超链接？复制后无法直接点击怎么办？**

答：根据项目规范，所有外部链接必须保持用户提供的原始字符串格式（裸域名禁止加 http:// 或 https://，带协议原样保留）。如需访问，请手动复制 URL 到浏览器地址栏，或使用 `scripts/check_urls.sh` 脚本批量打开（该脚本支持根据纯文本 URL 列表生成可点击的临时 HTML 页面）。

**问：批次索引 126/136 是什么意思？其中 136 是否会变化？**

答：126 表示当前资源批次在项目维护历史中的序号，136 表示项目计划维护的总批次数量。总批次数量不会频繁变化，仅在项目扩容时通过社区讨论和核心维护者投票决定增加。每个批次通常包含 3 到 8 个外部链接。

**问：裸域名如 jishudaquan.com 是否应该被理解为 https 或 http？项目是否有默认补全机制？**

答：项目不提供默认协议补全。用户必须按照资源列表中的原样手动输入协议或使用无协议访问（浏览器通常默认尝试 https 后回退 http）。验证脚本在执行 HEAD 请求时会对裸域名分别尝试 http 和 https，但该行为仅用于状态监控，不改变列表中存储的原始字符串。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:39:26
