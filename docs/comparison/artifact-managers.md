<!--
SPDX-FileCopyrightText: The OpenArtifact Authors

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Harbor、Nexus、Artifactory、Gitea 与 OpenArtifact 功能项对比

对比时间：2026-12-09 · 逐项能力矩阵 · 基于各产品当前发行版本。

本文把 **OpenArtifact** 与另外四个常被放在一起讨论的制品/包管理产品逐项对比：容器注册中心 **Harbor**、通用制品库 **Sonatype Nexus Repository**、通用制品平台 **JFrog Artifactory**、以及带包注册表的代码托管平台 **Gitea**。

- [Harbor](https://goharbor.io/)（CNCF Graduated，容器/OCI 注册中心）
- [Sonatype Nexus Repository](https://help.sonatype.com/en/sonatype-nexus-repository.html)（通用制品库，Nexus Repository 3）
- [JFrog Artifactory](https://jfrog.com/artifactory/)（通用制品平台）
- [Gitea](https://about.gitea.com/)（自托管 Git 服务，含包注册表）
- **OpenArtifact**（本次对比的一方）

> 只比较产品自身能力，不评价部署成本或服务质量。
>
> ✅ 原生/完整 · ⚠️ 部分支持，或有前提、或需付费档位 · ❌ 不支持 · ? 无法证实

## 定位：它们不是同一类东西

在逐项比较之前，先说清楚五者的定位，否则矩阵会被误读：

| 类别 | 产品 | 一句话 |
|---|---|---|
| 企业级通用制品平台 | Artifactory、Nexus | 格式最广、历史最长；核心能力（扫描、HA、联邦、SSO、提升）多为付费档位 |
| 开源多格式制品管理器 | **OpenArtifact** | 近 30 种格式，代理/聚合/联邦/扫描/安全内置且完全免费 |
| 容器/OCI 专用注册中心 | Harbor | 只服务 OCI 制品，但容器侧能力（扫描、不可变、GC、配额）非常完整 |
| 代码托管平台的包注册表 | Gitea | 包注册表是代码托管的附属能力，纯托管、无代理、无扫描 |

一句话结论：**Harbor 把容器做深，Gitea 把代码托管做深，Artifactory 与 Nexus 把格式与商业化做宽，OpenArtifact 把“免费且全量”的多格式制品管理做在一起**。它们在同一个表格里并非互相替代，而是服务不同的问题。

## 五个产品概览

| 项目 | Harbor | Nexus | Artifactory | OpenArtifact | Gitea |
|---|---|---|---|---|---|
| 厂商 | goharbor（CNCF 社区） | Sonatype | JFrog（NASDAQ: FROG） | The OpenArtifact Authors（社区） | go-gitea / Gitea Ltd |
| 当前版本 | 2.16.0（2026-11-10） | 3.99.1（2026-12-08） | 7.173.27 自管 / 7.181.2 SaaS | 0.28.0 | 28.4.0（2026-11-15）¹³ |
| 许可证 | Apache-2.0 | 源码 EPL-1.0¹ | 商业订阅² | **AGPL-3.0-or-later** | MIT |
| 免费版 | **全功能免费** | Community Edition（专有 EULA）¹ | OSS / JCR / CE C/C++² | **全功能免费** | 自托管全功能免费 |
| 技术栈 | Go + Angular + Python registry | Java | Java（内嵌 Tomcat） | Go + Vue 3 | Go + Vue 3 |
| 数据库 | PostgreSQL + Redis | H2（内嵌）/ PostgreSQL | PG / Oracle / MySQL / MSSQL / MariaDB | PostgreSQL | MySQL / PostgreSQL / MSSQL / SQLite3 |
| 默认存储 | 本地文件系统 | 本地 blob store | filestore | 本地文件系统 | 本地文件系统 |
| 存储后端 | FS/Azure/GCS/S3/Swift/OSS | FS/S3（Azure/GCS 付费） | FS/S3/GCS/Azure/DB | **FS/S3/GCS/Azure/OCI** | local/S3/Azure |
| 部署形态 | 单机 + K8s HA 集群 | 单机 + HA 集群（付费） | 单机 + HA（付费）+ SaaS | 单机 / 多副本 / web+worker 分离 | 单机为主，多实例共享 DB/Redis |
| 维护活跃度 | 高 | 高（商用发布快） | 高 | 活跃（首个提交 2026-04）²⁶ | 高 |

¹ `sonatype/nexus-public` 源码为 EPL-1.0，但官方明言 “OSS Core codebase will no longer receive updates”；免费路线改为 **Community Edition**（受专有 EULA 约束，非开源二进制），限额 **40,000 组件 / 100,000 请求/天**，超限即禁止新增组件。EPL-1.0 只对源码仓成立。
² Artifactory 为商业订阅制；免费版包括 Artifactory OSS（AGPL-3.0 标注见于发行渠道说明，官网定价页未单列）、JFrog Container Registry（JCR）与 CE for C/C++，均无扫描、无 HA、无联邦、无复制、项目上限 3。

## 包格式与仓库类型

| 能力 | Harbor | Nexus | Artifactory | OpenArtifact | Gitea |
|---|---|---|---|---|---|
| 支持的包格式（数量） | ⚠️ **仅 OCI 一类**⁸ | ✅ 约 26 种⁵ | ✅ **约 40 种**（最广） | ✅ 29 种 | ✅ 24 种 |
| 格式举例 | 镜像、Helm(OCI)、CNAB、WASM | Alpine、Maven、npm、PyPI、Docker、Go、Cargo、Conda、Swift、Terraform… | 上述全部 + Nix、Hugging Face、P2、Hex、LuaRocks、CocoaPods、AI 制品… | apk、deb、rpm、pacman、maven、npm、pypi、docker、helm、cargo、go、nix、terraform、gitlfs… | Alpine、Arch、Cargo、Composer、Conan、Conda、Container、Debian、Go、Helm、Maven、npm、NuGet、PyPI、RPM、RubyGems、Swift、Vagrant… |
| hosted（本地托管） | ✅ 项目 | ✅ | ✅ local | ✅ 除 cocoapods/huggingface/p2 全部 | ✅ 全部 |
| proxy（远程代理） | ✅ proxy-cache（限 1 上游） | ✅ | ✅ remote | ✅ 除 gitlfs 全部 | ❌ 无¹² |
| group（聚合） | ❌ 无 | ✅（并非每格式） | ✅ virtual | ✅ 除 cocoapods/gitlfs/p2 全部 | ❌ 无¹² |
| generic / raw 仓库 | ✅ user-defined OCI artifact | ✅ Raw（三态） | ✅ Generic（三态）+ 自定义 layout | ✅ raw（三态，可 `retain_cached_files`） | ⚠️ Generic 包 |
| 格式特有元数据 | ⚠️ OCI index/manifest list | ✅ packument/maven-metadata/index.yaml/repodata/PEP 503… | ✅ 全部自动生成 | ✅ 全部自动生成 | ✅ 各协议端点齐备 |
| 版本命名/校验规则 | ? 仅 OCI tag 规则 | ⚠️ Maven Release/Snapshot/Mixed | ✅ Repository Layouts（含 snapshot 正则） | ✅ semver/pep440/maven/gem 等版本方案 | ⚠️ 按格式校验 + `semver_compatible` |

格式数只是“宽度”。Nexus 与 Artifactory 的历史包袱与付费门禁较多；OpenArtifact 在相近的格式覆盖上把三类仓库、代理缓存与聚合语义一并免费提供。

## 代理与聚合

| 能力 | Harbor | Nexus | Artifactory | OpenArtifact | Gitea |
|---|---|---|---|---|---|
| 代理缓存 + TTL/离线 | ⚠️ 7 天保留，逐次回源比对 | ✅ 组件/元数据年龄、负缓存、auto-blocking | ✅ 元数据缓存周期、离线开关、Zap | ✅ cache/negative/stale TTL、`min_age_hours`、blocked | ❌ |
| 上游认证与凭据加密 | ✅ Access ID/Secret | ✅ HTTP/HTTPS + preemptive | ✅ Remote Credentials | ✅ Basic（内含 Docker token 服务流程） | ❌ |
| 聚合合并语义 | ❌ | ✅ 配置顺序，先命中者胜 | ✅ 本地→缓存→远端，类内可排序 | ✅ 元数据合并 + 托管优先，文件归属成员 | ❌ |
| 同仓库多上游/负载均衡 | ❌ 单上游 | ❌ 单 URL（proxy nodes 扩吞吐） | ⚠️ 单 URL（Smart Remote 可代理另一实例） | ⚠️ 单上游²¹ | ❌ |
| 上游故障降级（stale 兜底） | ✅ 返回已缓存镜像 | ⚠️ 仅已缓存组件 | ✅ 返回旧的 HTTP 200 | ✅ `Warning: 110` + `max_stale_seconds` | ❌ |

四者里，**Artifactory 与 OpenArtifact 的代理语义最完整**（TTL、负缓存、serve-stale、聚合合并）。Harbor 只有单上游的只读拉穿；Gitea 完全没有代理概念。

## 客户端兼容

| 能力 | Harbor | Nexus | Artifactory | OpenArtifact | Gitea |
|---|---|---|---|---|---|
| 真实包管理器直连 | ✅ docker/helm/oras/cosign | ✅ 各格式原生客户端 | ✅ 各格式原生客户端 | ✅ 各格式原生客户端 | ✅ 各格式原生客户端 |
| 客户端配置片段生成 | ✅ 可复制 pull 命令 | ✅ 各格式文档示例 | ✅ **Set Me Up**（可注入 token） | ✅ 由同一源生成、web 与文档一致 | ⚠️ 包页渲染安装/推送命令 |
| 客户端用 token 认证 | ✅ token service + robot | ⚠️ 按格式 Bearer realm；通用 token 付费 | ✅ Bearer 或 Basic 密码 | ✅ Bearer 或 Basic（token 作密码） | ✅ PAT（Basic-with-token 等） |

这一项五者都不弱。差别在细节：Artifactory 的 Set Me Up 与 OpenArtifact 的“配置片段单一来源生成”体验最好；Nexus 的通用 User Token 在免费版不可用，只能靠各格式原生 realm。

## 认证

| 能力 | Harbor | Nexus | Artifactory | OpenArtifact | Gitea |
|---|---|---|---|---|---|
| 本地用户 + 密码策略 | ⚠️ PBKDF2-SHA256，无复杂度策略¹⁰ | ⚠️ 正则校验，重置回 `admin123` | ✅ 完整密码/锁定策略、加密策略 | ✅ Argon2id + 强制首登改密 | ✅ argon2/pbkdf2 + 复杂度 + 弱密码库 |
| LDAP / AD | ✅ | ✅（免费功能） | ✅ | ❌²⁰ | ✅ |
| OIDC / SAML / SSO | ⚠️ OIDC ✅，SAML ❌ | ⚠️ SAML/OIDC 付费 | ⚠️ 按档位付费，免费版无 SSO²⁷ | ✅ OIDC/SAML/OAuth2 免费 | ⚠️ OIDC ✅，SAML 仅企业版 |
| 机器人/服务账号 | ✅ robot（项目级/系统级） | ⚠️ Service Account Token（付费） | ⚠️ Access Token + transient user | ✅ service accounts（+ Quay 机器人兼容） | ⚠️ Bot 用户 + deploy token |
| API token（作用域/TTL/撤销） | ⚠️ 无独立对象 | ⚠️ User Token 付费、无细粒度 scope | ✅ scoped token（含 audience/TTL/撤销） | ✅ access/deploy，scope=权限目标，TTL≤2 年 | ✅ PAT 带 `read/write:` scope |
| 2FA / MFA | ❌¹⁰ | ? 未见 | ⚠️ 经 MyJFrog 启用 | ❌²⁰ | ✅ TOTP + WebAuthn |

这里最值得注意的一句：**OpenArtifact 提供免费的 OIDC 与 SAML**（其余四者的 SAML 要么缺失、要么付费），但**同时缺少 MFA 与 LDAP**——Gitea 反而是唯一把 TOTP/WebAuthn 和 LDAP 都免费给的。

## 授权

| 能力 | Harbor | Nexus | Artifactory | OpenArtifact | Gitea |
|---|---|---|---|---|---|
| RBAC 粒度 | ✅ 项目角色 + 2.16 自定义角色 | ✅ Privilege→Role→User | ✅ 权限目标 + 项目角色 | ✅ 权限目标（仓库+路径+动作）+ 项目 | ✅ 用户/组织/团队/仓库 |
| 匿名/公开访问 | ✅ 项目 public/private | ✅ anonymous + 角色 | ✅ 匿名开关 + 匿名用户权限 | ✅ public 标志或全局匿名读 | ✅ owner 公开或成员 |
| 按路径/按镜像授权 | ❌ 仅项目级 | ✅ Content Selector（Docker 到命名空间） | ✅ Ant 风格路径规则 | ✅ 路径模式 + Docker 按镜像（oci path） | ⚠️ 包名级，无路径 ACL |
| 组/权限继承 | ✅ 用户或组 | ✅ 嵌套 role + 默认角色 | ✅ 组 + 项目角色覆盖 | ✅ 项目成员/组、角色 | ✅ 团队 Unit |

**Artifactory、Nexus 与 OpenArtifact 都支持“仓库内按路径/按镜像”的细粒度授权**；Harbor 只能停在项目级，Gitea 停在包名+owner 级。OpenArtifact 与 Artifactory 的 Docker 镜像级 scope 最接近。

## 存储与生命周期

| 能力 | Harbor | Nexus | Artifactory | OpenArtifact | Gitea |
|---|---|---|---|---|---|
| 内容寻址 + 跨仓库去重 | ⚠️ 项目内计一次，跨项目重复 | ❌ UUID 落盘，不跨仓库去重¹⁹ | ✅ **SHA1/SHA256 全局去重** | ✅ **sha256 全局去重 + 引用计数** | ✅ sha256 跨包去重 + 引用计数 |
| 存储后端 | ✅ 6 种（无 OCI） | ⚠️ FS/S3 免费，Azure/GCS 付费 | ✅ 多后端（云存储付费/免费区分） | ✅ FS/S3/GCS/Azure/OCI | ⚠️ local/S3/Azure |
| 存储配额 | ✅ 项目级 | ⚠️ 仅 blob store 软配额 | ⚠️ 项目级，仅管理员 | ✅ **仓库级 + 项目级**（免费） | ✅ owner 级 |
| 清理/保留/GC | ✅ GC + tag retention | ⚠️ Cleanup Policies 疑付费⁶ | ✅ Cleanup Policies（付费档） | ✅ 每仓库清理策略 + 未引用 blob 回收 | ✅ owner 清理规则 + `cron.cleanup_packages` |
| 回收站/软删除 | ❌ 删除不可恢复¹¹ | ⚠️ Trash（付费） | ✅ Trash Can | ✅ trash（默认 7 天） | ❌ 删除即永久 |
| 不可变 tag / 标签 | ✅ tag immutability + label | ⚠️ Component Tagging 付费；OCI/Docker 可近似 | ⚠️ 无通用开关；RB 不可变 | ✅ `immutable_releases`（含 Docker 全 tag） | ❌ tag 可覆盖 |
| 元数据重新生成 | ❌ | ✅ Rebuild 任务族 | ✅ 各格式 Calculate API | ✅ 后台按格式重建 | ⚠️ 仅 `doctor` |
| 发布包 / 制品提升 | ❌ | ⚠️ Staging & Promotion（付费） | ✅ **Release Bundle v2 / RLM**（付费档）¹⁷ | ✅ **release bundle + 提升管线**（免费） | ❌ |

**内容寻址去重**：Artifactory、OpenArtifact、Gitea 都是真内容寻址；Nexus 用随机 UUID 命名 blob，只在同一 blob store/仓库内复用，**不跨仓库按校验和去重**¹⁹；Harbor 只在项目内计一次。
**发布包/提升**：付费的 Artifactory RLM 最强但正在退场¹⁷，OpenArtifact 免费提供等价能力，Harbor 与 Gitea 都没有。

## 安全

这是差距最大的一节。**Artifactory 的扫描完全在独立付费产品里，Nexus 的免费扫描只覆盖代理仓库，Gitea 基本空白，而 Harbor 与 OpenArtifact 把扫描内置在开源产品中。**

| 能力 | Harbor | Nexus | Artifactory | OpenArtifact | Gitea |
|---|---|---|---|---|---|
| 漏洞扫描 | ✅ **Trivy 内置**（免费） | ⚠️ 免费 RHC 仅代理仓库⁴ | ⚠️ **独立付费 Xray**³ | ✅ **Trivy + Grype + osv 内置**（免费） | ❌¹⁴ |
| OSV / 上游漏洞库 | ⚠️ 用 Trivy DB | ❌ | ⚠️ Xray 自有库，无 OSV | ✅ osv + 本地 OSV 镜像（可离线） | ❌ |
| 许可证合规扫描 | ❌ | ⚠️ RHC 警告；完整需付费 | ⚠️ Xray（付费） | ✅ 内置许可策略 | ❌ |
| 密钥/敏感信息扫描 | ❌ | ❌ | ⚠️ JAS（高付费档） | ✅ 内置 secret 扫描 | ❌ |
| SBOM（SPDX/CycloneDX） | ⚠️ Trivy 生成 SPDX | ❌ 本体不生成 | ⚠️ Xray 导出（付费） | ✅ CycloneDX + SPDX 2.3/3.0 | ❌ |
| VEX / CSAF | ⚠️ 未文档化 | ❌ | ⚠️ CycloneDX VEX，无 CSAF | ✅ OpenVEX/CycloneDX VEX + 供应商 CSAF 订阅 | ❌ |
| 隔离/门禁/阻断下载 | ✅ 按严重度阻断 + 内容信任 | ⚠️ 需付费 Firewall + IQ Server | ⚠️ Xray policy 阻断提升；Curation 阻断下载 | ✅ 隔离 + 阻断下载 + 提升门禁 | ❌ |
| 签名（cosign/Notary/Notation） | ✅ cosign + Notation | ⚠️ OCI Referrers 存取 | ✅ cosign 2.0 / Notary；**无 Notation** | ✅ cosign/Tekton Chains 校验 + provenance 门禁 | ⚠️ 仅格式原生 GPG |
| 元数据 GPG / 包签名 | ⚠️ 非包管理器 | ⚠️ 仅 APT/Yum 元数据 | ✅ 多格式 GPG + 密钥管理（付费档） | ✅ APT/RPM/pacman GPG、apk RSA、nix ed25519、RPM 包签名 | ⚠️ deb/rpm/alpine/helm provenance |
| 敏感信息静态加密 | ✅ AES-128-CFB | ✅ secrets 表 + SHA-256 派生 | ✅ master key + Vault | ✅ AES-256-GCM（`OPENARTIFACT_SECRET_KEY`） | ⚠️ 全局 `SECRET_KEY` |

**OpenArtifact 在安全宽度上是本表最全的免费方案**：漏洞、密钥、许可证三类扫描 + SBOM + VEX/CSAF + 隔离/门禁 + 爆炸信号（CISA KEV / FIRST EPSS）都在开源产品内。Harbor 在容器场景的阻断与不可变做得很好，但无许可证/密钥扫描与 VEX。Artifactory 的能力最深，代价是几乎每一项都要额外买 Xray / JAS / Curation。Gitea 需要外挂。

## 运维与可观测

| 能力 | Harbor | Nexus | Artifactory | OpenArtifact | Gitea |
|---|---|---|---|---|---|
| 审计日志 | ⚠️ 可查、可转发，非防篡改 | ⚠️ JSON 文件，90 天 | ⚠️ 文件日志，SaaS 另有 | ✅ 审计日志 + 保留期 + 导出（keyset 分页） | ⚠️ 28.0 新增且默认关闭¹⁵ |
| Webhook / 事件订阅 | ✅ | ✅ + HMAC | ✅ 多域事件过滤 | ✅ + HMAC + 重试 + 投递记录 | ✅ 多作用域 + HMAC |
| 指标（Prometheus） | ✅ | ✅ | ✅ OpenMetrics（付费档） | ✅ | ✅ |
| OpenTelemetry 追踪 | ✅ OTel + Jaeger | ❌ | ? 未见 | ✅ OTLP（traces/metrics/logs） | ❌ |
| 健康检查 / 结构化日志 | ✅ | ⚠️ 多文件，非严格结构化 | ✅ JSON 访问日志 | ✅ `/health` `/ready` + 结构化日志 | ✅ `/api/healthz` |
| 备份/恢复/灾备 | ⚠️ Velero，需置只读 | ✅ DB+blob+node | ✅ 全量/增量 + 导入导出 | ✅ 备份 + 复制 + 分层 + **DR 日志与 `rebuild`** | ⚠️ `gitea dump`，需停机 |
| 从零重建（灾难恢复日志） | ❌ | ⚠️ Data Repair | ⚠️ 导入导出 | ✅ **行日志 sidecar + `openartifact rebuild`** | ❌ |

**OpenArtifact 与 Artifactory 的可观测最完整**；Nexus 没有 OTel，Gitea 也没有。灾备重建上，只有 OpenArtifact 提供“空库从存储重建”的灾备日志。

## 生态与工程化

| 能力 | Harbor | Nexus | Artifactory | OpenArtifact | Gitea |
|---|---|---|---|---|---|
| REST API + OpenAPI | ⚠️ 有规范，SDK 未证实 | ⚠️ 有 Swagger，无官方 SDK | ✅ 极广 + OpenAPI 3.0 + Java client | ✅ 239 路径 + OpenAPI + 交互式参考 | ✅ `/api/v1` + Swagger + Go SDK |
| CLI | ✅ `harbor-cli` | ⚠️ 无通用 CLI（Groovy 脚本 2026-12 EOL） | ✅ `jf`（取代 `jfrog rt`） | ✅ `oa` | ✅ `gt` |
| 声明式配置 | ⚠️ 单 YAML，无全量 env | ⚠️ 无 YAML 声明式 | ✅ system.yaml + env | ✅ **`oa apply`/`diff`/`export` YAML GitOps** | ✅ app.ini + env |
| 插件/扩展机制 | ⚠️ 仅扫描器/复制适配器 | ✅ OSGi bundle / 新格式 | ✅ Groovy 插件 / JFrog Workers | ⚠️ 格式编译期注册，无运行时插件²⁵ | ⚠️ 无插件框架（Actions 外挂） |
| 多实例联邦 | ⚠️ 仅单向 replication⁹ | ❌ 未发布⁷ | ✅ **Federation**（付费）¹⁶ | ✅ **Federation**（免费，P2P） | ❌ |
| 从其他库迁移导入 | ⚠️ 复制端点含 Artifactory | ⚠️ 支持自 Artifactory | ✅ **Nexus Migrator** + 文件树 | ✅ `oa import nexus/artifactory`²² | ❌ 仅代码仓库 |
| AI / MCP | ❌ | ⚠️ MCP 属 Sonatype Guide | ✅ **JFrog MCP Server**（SaaS 全档） | ✅ MCP + 可选 LLM 分析 | ❌ |
| 搜索²⁴ | ⚠️ 项目/仓库名 | ⚠️ SQL 搜索（3.88 移除 ES） | ✅ **AQL + properties + build-info**¹⁸ | ✅ name/format/repo/project/prop/sha256²³ | ⚠️ 按 owner+type + 格式原生 |
| Web UI（i18n / 暗色） | ✅ 10 语言 + 暗色 | ⚠️ 英文，未文档化 | ? 未文档化 | ✅ 11 语言 + 暗色 + PWA | ✅ 28 语言 + 暗色 |
| 开源治理（免费可复现） | ✅ | ❌ OSS Core 停更¹ | ❌ 闭源商业 | ✅ 全源码 + CI 门禁 | ✅ |
| 商业/社区支持 | ⚠️ 社区 + 第三方发行版 | ✅ 付费档 + 社区 | ✅ 分级 SLA | ⚠️ 社区²⁶ | ✅ 社区 + Gitea Ltd |

**多实例联邦**这一格最能说明问题：Artifactory 与 OpenArtifact 有真正的联邦，Nexus 的尚未发布（官方标 “Coming Soon”）⁷，Harbor 与 Gitea 没有。

## 各自的位置

| 产品 | 最强的地方 | 最该注意的短板 |
|---|---|---|
| **Harbor** | 容器/OCI 侧的完整度：内置 Trivy 扫描、tag 不可变、GC 与保留、项目配额、内容信任阻断，且全免费 | 只支持 OCI 制品⁸；权限只到项目级；无 2FA¹⁰；删除不可恢复¹¹ |
| **Nexus** | 约 26 种格式**全部在免费版可用**⁵；三态仓库模型与 OSGi 插件生态成熟 | 免费版被 40k 组件/天请求限额锁死¹；OSS Core 停更；联邦未发布⁷；扫描只覆盖代理仓库⁴；blob 非内容寻址¹⁹ |
| **Artifactory** | 格式最广（约 40 种）、内容寻址全局去重、AQL/properties/build-info、真正的联邦¹⁶、官方 MCP | 关键能力几乎全在付费档：扫描=Xray³、密钥=JAS、隔离=Curation；RLM/RB v2 正在退场¹⁷；闭源、发布受控 |
| **OpenArtifact** | **免费把多格式 + 代理/聚合 + 联邦 + 扫描/安全 + 提升 + DR 重建放在一起**；29 格式三态齐备 | 项目新、社区小²⁶；无 MFA / LDAP²⁰；无多上游²¹；无 PURL 检索²³；无运行时插件框架²⁵；不支持从 Harbor 导入²² |
| **Gitea** | 自托管代码托管 + 24 格式包注册表一体，MIT 全免费；TOTP/LDAP 齐全；sha256 去重 | 包注册表纯托管：无代理、无聚合、无缓存 TTL¹²；安全能力基本空白¹⁴；无回收站、无不可变、无提升 |

## 选型建议

| 你的场景 | 建议 |
|---|---|
| 只要容器镜像，且要内置扫描与不可变 tag | **Harbor**：容器侧免费能力最完整 |
| 已深度使用 Sonatype 生态，能接受限额或购买 Pro | **Nexus**：格式全在免费版，付费买 HA/SAML/扫描 |
| 预算充足，需要约 40 种格式 + 联邦 + 深度扫描 + 合规门禁 | **Artifactory + Xray**：能力最强，成本与许可最重 |
| 预算有限但要**多格式 + 代理聚合 + 联邦 + 扫描 + 安全 + 提升**，且要求源码可控 | **OpenArtifact**：这些能力在开源产品里免费提供 |
| 主要托管源码，顺便存包，能接受无代理/无扫描 | **Gitea**：代码与包一体，MIT 全免费 |
| 需要“staging→release 提升 + 保留策略 + 不可变”的严格制品治理 | OpenArtifact（免费）或 Artifactory RLM（付费，但注意 2028 EOL）¹⁷；Harbor/Gitea/Nexus 免费版不满足 |
| 需要按镜像/按路径的细粒度授权 | Artifactory、Nexus 或 OpenArtifact；Harbor 与 Gitea 做不到 |
| 需要 MFA 与 LDAP | Gitea、Harbor、Nexus、Artifactory；**OpenArtifact 目前两者都没有**²⁰ |

### OpenArtifact 的取舍

OpenArtifact 0.28.0 把“多格式 + 代理/聚合 + 联邦 + 扫描/安全 + 提升 + 灾备重建”放进一个 AGPL 免费产品里，这是它与另外四者最核心的差别。已有内容：

- 29 种格式，除少数例外均可 hosted/proxy/group，代理缓存有 TTL、负缓存、serve-stale；
- 内容寻址 sha256 全局去重 + 引用计数，回收站与每仓库不可变发布（含 Docker 全 tag）；
- 内置 Trivy/Grype/osv 扫描、密钥与许可证扫描、SBOM（CycloneDX/SPDX）、VEX/CSAF、隔离与阻断、CISA KEV/EPSS；
- 免付费的 OIDC/SAML SSO、服务账号、scoped token、项目与仓库两级 RBAC 与配额；
- release bundle 与提升管线、声明式 `oa apply`、`oa import nexus/artifactory`、MCP 与可选 AI 分析；
- 行日志 sidecar 与 `openartifact rebuild` 的灾备重建，存储分层、复制与备份。

仍需说明的地方：

- **项目年轻**：首个提交 2026-04-26，12 位贡献者、588 次提交；社区规模与商业支持不及另外四者²⁶。
- **认证缺口**：无 TOTP/2FA/MFA，也无 LDAP/Active Directory；仅 OIDC/SAML/OAuth2²⁰。
- **代理为单上游**：一个代理仓库绑定一个上游，需要多上游时自建多个代理再用 group 聚合²¹。
- **无 PURL 检索**：搜索按 name/format/repo/project/prop/sha256；PURL 只用于 SBOM 与漏洞匹配²³。
- **无运行时插件框架**：新格式在编译期注册，没有 Nexus/Artifactory 那样的扩展机制²⁵。
- **不支持从 Harbor 导入**：`oa import` 覆盖 Nexus 与 Artifactory²²。

## 对比口径

- 以各产品 2026-12 当前发行版本为准：Harbor 2.16.0、Nexus 3.99.1、Artifactory 7.173.27（自管）、OpenArtifact 0.28.0、Gitea 28.4.0。
- “支持”按**默认实现**判断；付费档位、加购产品与前提条件都在备注中显式标注，不计为默认免费能力。
- 同一能力在不同产品的“完整”标准不同（例如 Harbor 的“格式”指 OCI 制品族），逐格判断时以产品自身语义为准。
- 版本与判定会随各产品演进变化，发布前建议重新核对；`?` 表示未能从一手来源证实。

## 主要来源

| 产品 | 一手来源 |
|---|---|
| Harbor | github.com/goharbor/harbor（releases、README、源码）；goharbor.io/docs；CNCF 项目页 |
| Nexus | help.sonatype.com（versions-status、tiers-and-feature-availability、feature-matrix、formats、cleanup-policies、各功能页）；github.com/sonatype/nexus-public |
| Artifactory | docs.jfrog.com（release-notes、feature-comparison-matrix、supported-package-types、checksum-based-storage、federated-repositories、mcp-server）；jfrog.com/pricing |
| OpenArtifact | 本仓库源码与 `docs/formats/README.md`、`docs/repositories/hosted-proxy-group.md`、`docs/security/*`、`docs/operations/*` |
| Gitea | docs.gitea.com（packages/overview、packages/storage、config-cheat-sheet、audit-logging、authentication）；github.com/go-gitea/gitea |

## 备注

¹ Nexus 的 `nexus-public` 源码为 EPL-1.0，但官方声明 OSS Core 不再更新；免费路线为 Community Edition（专有 EULA），限额 40,000 组件 / 100,000 请求/天，超限禁止新增组件。

² Artifactory 免费版只有 Artifactory OSS（AGPL-3.0 标注见于发行渠道说明）、JCR 与 CE for C/C++；均无 Xray、无 HA、无联邦、无多站点复制、无自定义 layout，项目上限 3。

³ Artifactory 的扫描能力全部来自独立付费产品：JFrog Xray（Pro X 起）、JFrog Advanced Security（Enterprise X 加购或 Enterprise+）、JFrog Curation（阻断下载）。Artifactory 侧只有一个 “Enable Indexing in Xray” 复选框。

⁴ Nexus 免费的 Repository Health Check 只分析**代理仓库**中的组件（Maven/npm/NuGet/PyPI/RubyGems/Yum），CE 只给汇总；**不扫描托管自有制品**；策略门禁/隔离/阻断需付费 Repository Firewall 且自托管 Pro+ 还要外挂 IQ Server。

⁵ Nexus `formats.html` 列的约 24–26 种格式在 Community/Pro/Pro+ 三档均为 “Yes”——**格式本身不按档位收费**，付费门禁的是 HA、SAML、Azure/GCS blob store、复制、提升、Component Tagging、Trash、User/Service Account Token 等功能。

⁶ Nexus 的 Cleanup Policies 帮助页头部只列 Pro/Pro+/Enterprise/Cloud/Self-Hosted，未含 Community，疑为付费门禁；但官方 tiers 与 feature matrix 两页均未把清理策略列为付费项，口径冲突，使用时建议实测。

⁷ Nexus 的 Federation 在官方 tiers 页标记为 Enterprise 栏的 “Coming Soon”，**尚未发布**；现有 Content Replication 为单向预取，官方明确其“不适用于灾备”。

⁸ Harbor 只支持 OCI 制品（镜像、Helm(OCI)、CNAB、WASM、SBOM、签名等），**不支持任何非 OCI 包格式**（无 npm/pypi/maven/nuget/deb/rpm）。

⁹ Harbor 的 replication 是规则驱动的**单向** push/pull（手动/定时/事件触发），不是实例间互为镜像的联邦；proxy-cache 也只是单项目、单上游的只读拉穿。

¹⁰ Harbor 无 2FA/MFA（需求 #1280 自 2016 年开放至今），也无密码复杂度策略。

¹¹ Harbor 的 `artifact_trash` 仅供保留/GC 使用，无用户可见回收站，删除后无法恢复。

¹² Gitea 包注册表为**纯 hosted**：无 remote/代理、无 group/聚合、无多上游、无缓存 TTL、无 stale 兜底。

¹³ Gitea 版本号在 v28.0.0（2026-09-29）从 1.x 改为 28.x；本文以 v28.4.0 为准。

¹⁴ Gitea 无内置漏洞扫描、无密钥扫描、无 SBOM、无门禁；只能靠 Gitea Actions 外挂第三方。

¹⁵ Gitea 的审计日志为 28.0（2026-09-29）新增，**默认关闭**（`[audit].RECORD_OUTPUT`），且不记录只读访问与登录。

¹⁶ Artifactory 的 Federated Repositories 为事件驱动、**双向**近实时同步（元数据连续同步、二进制异步拉取），需 **Enterprise X 或 Enterprise+** 且 Artifactory 7.18.3+。

¹⁷ Artifactory Release Lifecycle Management（Release Bundle v2）功能开发已于 2026-07-31 停止（仅保留关键安全修复），**EOL 2028-01-31**，官方建议迁移到 JFrog AppTrust（仅 Enterprise+ / JFrog Ultimate）。

¹⁸ Artifactory 的 AQL Archive(Class) 域自 2024 Q3 弃用；部分高级搜索、属性集、构建提升与 Groovy 插件需 Pro 及以上。

¹⁹ Nexus 的 blob 以随机 UUID 命名并混淆落盘，**不是内容寻址**；所谓“去重”仅在同一 blob store/同一仓库内复用同一 blob，不跨仓库按校验和去重。

²⁰ OpenArtifact 无 TOTP/2FA/MFA，也无 LDAP/Active Directory；SSO 通过 OIDC、SAML 与 OAuth2。

²¹ OpenArtifact 一个代理仓库只绑定一个上游；需要多上游时创建多个代理仓库再用 group 聚合。

²² OpenArtifact 支持 `oa import nexus` 与 `oa import artifactory`，**不支持从 Harbor 导入**。

²³ OpenArtifact 搜索支持 `name:` `format:` `repo:` `project:` `prop:` `sha256:` 限定词，**不支持 PURL（`pkg:`）检索**；PURL 仅用于 SBOM 与漏洞匹配。

²⁴ 本表五个产品**均不提供 PURL 检索**；部分产品在 SBOM/漏洞侧内部使用 PURL，但不是对外查询接口。

²⁵ OpenArtifact 没有运行时插件框架，格式在编译期注册；Nexus（OSGi bundle）与 Artifactory（Groovy / JFrog Workers）提供扩展机制。

²⁶ OpenArtifact 项目较新：首个提交 2026-04-26，12 位贡献者、588 次提交；社区与商业支持规模小于其余四者。

²⁷ Artifactory 免费版（OSS/JCR/CE）无任何 SSO；SAML/OIDC 需 Pro X 及以上。
