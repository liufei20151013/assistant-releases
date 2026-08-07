# JumpServerAssistant · JumpServer 小助手

<p align="center">
  <img src="https://img.shields.io/github/v/release/jumpserver-south/assistant-releases?style=for-the-badge&label=Latest%20Release&color=00b96b" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-1e6fff?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Stack-Golang%20%7C%20Wails%20%7C%20Vue3-00b96b?style=for-the-badge" />
</p>

<p align="center">
  <b>JumpServer 企业版 · 运维效率工具箱</b><br/>
  批量数据导入 · 数据导出 · 资产迁移 · 设备巡检 · 资产审计
</p>

---

**JumpServerAssistant**（JumpServer 小助手）是一款面向 [JumpServer](https://www.jumpserver.org/) 企业版的桌面管理工具，基于 **Golang + Wails + Vue 3** 技术栈构建。它把管理员日常高频的批量数据管理、资产迁移、巡检、审计与数据清理工作集中到统一界面，并提供 Linux 命令行版本适配无图形界面环境。

> 本仓库是 **JumpServerAssistant 安装包发布仓库（Release）**，用于分发安装包与版本说明，不承载产品源代码。

---

## 核心能力

| 能力 | 说明 |
| --- | --- |
| 批量数据导入 | 用户、主机、网络设备、数据库、云服务、Web、账号、授权规则，提供 Excel 模板 |
| 数据导出 | 账号数据、资产授权明细导出，支持 CSV / Excel，可按组织导出 |
| 资产迁移 | 同站组织间、跨站资产迁移，联动账号、授权规则、授权用户、用户组与节点 |
| 用户迁移 | 用户及所属用户组跨组织 / 跨站迁移，跨站可设置初始密码 |
| 友商迁移 | 绿盟（NSFOCUS）堡垒机数据迁移 |
| 设备巡检 | 巡检堡垒机与业务主机，覆盖服务状态与等保三级安全配置 |
| 资产审计 | 端口探测 + 长期未连接 + 重复资产检测，输出 HTML / DOCX / CSV 报告 |
| 数据库迁移 | MySQL / PostgreSQL 双向按表迁移结构与数据 |
| 数据清理 | 按组织清理或移出资源，执行前展示影响预览 |
| 国际化与主题 | 中英文界面，浅色 / 深色 / 跟随系统主题 |
| 命令行模式 | Linux 提供 CLI：import / export / inspect |

### 详细能力

- **批量数据导入**：对 JumpServer OpenAPI 导入能力进行封装，支持用户、主机、网络设备、数据库、云服务、Web 资产、账号、资产授权规则八类 Excel 模板；导入方式支持创建、覆盖更新、追加更新，并提供进度查看。
- **数据导出**：支持账号数据导出；授权导出支持组织选择、精简 / 明细两种粒度、CSV / XLSX 两种格式，便于周期性审计授权覆盖关系。
- **资产迁移**：支持同站 A 组织迁移到 B 组织，或跨站迁移；可联动迁移账号（含密码）、账号模板、授权规则、授权用户、用户组与子节点。目标站点存在同名授权规则时自动更新，迁移站点信息持久化保存，重复迁移无需重新配置。
- **用户迁移**：将源站点指定组织的用户及所属用户组迁移到目标站点 / 组织；跨站迁移需设置初始密码。
- **友商迁移**：绿盟堡垒机数据按属性映射导入用户、用户组、资产、账号、节点与授权。
- **设备巡检**：登记堡垒机或业务主机后一键巡检，检查服务运行、网络连接等信息，输出 HTML / Excel / JSON 报告，可用于排查环境问题。
- **资产审计**：通过 SSH 登录堡垒机，在 `jms_core` 容器内执行审计；对资产全部已配置端口做 TCP 探测，按最后会话时间识别长期未连接资产，按 IP + 类型识别重复资产，输出 HTML / DOCX / CSV 报告，辅助 License 容量治理。
- **数据库迁移**：支持 MySQL / PostgreSQL 双向迁移，可按表迁移表结构与数据；支持使用内置 JumpServer 建表 SQL（如 v4.10.17-lts）或自定义 SQL 初始化目标结构，也支持删除重建目标库。数据库密码本地 AES 加密存储。
- **数据清理**：按多个组织选择资源类型，清理前展示影响预览；支持删除数据或移出组织，可清理后删除组织，操作不可逆。

---

## 界面预览

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%"><img src="docs/images/login.png" alt="登录" width="100%" /><br/><b>系统设置</b> · 配置站点与 AKSK</td>
      <td align="center"><img src="docs/images/import.png" alt="数据导入" width="100%" /><br/><b>数据导入</b> · 多类对象模板化批量导入</td>
    </tr>
    <tr>
      <td align="center"><img src="docs/images/export.png" alt="数据导出" width="100%" /><br/><b>数据导出</b> · 账号与授权明细导出</td>
      <td align="center"><img src="docs/images/migrate.png" alt="数据迁移" width="100%" /><br/><b>数据迁移</b> · 组织间 / 跨环境资产与用户迁移</td>
    </tr>
    <tr>
      <td align="center"><img src="docs/images/inspect.png" alt="设备巡检" width="100%" /><br/><b>设备巡检</b> · 堡垒机及业务主机巡检</td>
      <td align="center"><img src="docs/images/asset_audit.png" alt="设备审计" width="100%" /><br/><b>设备审计</b> · 一键审计资产活跃情况</td>
    </tr>
    <tr>
      <td align="center"><img src="docs/images/firend_migrate.png" alt="友商迁移" width="100%" /><br/><b>友商迁移</b> · 绿盟数据属性映射迁移</td>
    </tr>
  </table>
</div>

---

## 技术架构

```mermaid
flowchart LR
    subgraph GUI[桌面应用层]
        UI[Vue 3 + Element Plus<br/>Tailwind CSS]
    end

    subgraph Core[核心逻辑层]
        API[JumpServer OpenAPI 客户端]
        IMP[导入引擎]
        EXP[导出引擎]
        MIG[资产 / 用户迁移引擎]
        ADMIN[数据库迁移 / 数据清理引擎]
        AUD[巡检 / 资产审计引擎]
    end

    subgraph CLI[命令行层]
        CMD[assistant CLI<br/>import / export / inspect]
    end

    UI <--> Core
    CMD --> Core
    Core --> AUTH[AK/SK 签名认证]
    AUTH --> JMS[(JumpServer<br/>企业版 v3.10+ / v4.10+)]
```

- **Golang**：核心业务逻辑与并发导入 / 迁移 / 审计 / 巡检引擎，CLI 编译为单二进制。
- **Wails**：桌面壳层，Go 与前端通过原生绑定通信，打包体积小、资源占用低。
- **Vue 3 + Element Plus + Tailwind CSS**：响应式界面、主题与国际化能力。
- **JumpServer OpenAPI**：基于管理员 AK/SK 调用官方接口，操作可审计。

---

## 支持平台

| 平台 | 架构 | 安装包 |
| --- | --- | --- |
| Windows | amd64 | `JumpServerAssistant-windows-amd64-<version>.exe` |
| macOS | Intel (amd64) | `JumpServerAssistant-darwin-amd64-<version>.dmg` |
| macOS | Apple Silicon (arm64) | `JumpServerAssistant-darwin-arm64-<version>.dmg` |
| Linux | amd64 / arm64 | `JumpServerAssistant-linux-<arch>-<version>_command.tar.gz`（命令行版） |

> Linux 安装包为命令行版本，解压后的 `assistant` 仅支持命令行操作，使用方式见下文「命令行模式」。

---

## 快速开始

### 1. 下载安装

前往 [Releases](https://github.com/jumpserver-south/assistant-releases/releases) 下载对应平台的最新安装包并完成安装。

### 2. 配置站点

使用 **JumpServer 企业版管理员账号** 登录堡垒机 Web 页面，在 `个人信息 → API Key` 中创建 Access Key / Access Secret（AKSK）。

打开 JumpServerAssistant，进入 **系统设置**，填写：

| 配置项 | 说明 |
| --- | --- |
| 站点地址 | JumpServer 堡垒机访问地址 |
| Access Key | AccessKeyID |
| Access Secret | AccessKeySecret |

点击保存后即可使用全部功能。

> 目标站点需要为 **JumpServer 企业版 v3.10+ / v4.10+**。

### 3. 开始使用

- **数据导入**：选择导入类型 → 下载 Excel 模板 → 填写数据 → 上传文件，完成批量导入。
- **数据导出**：选择账号或授权明细 → 按组织导出 CSV / XLSX。
- **资产 / 用户迁移**：配置原站点与目标站点 → 选择组织 / 节点 → 迁移并核验目标站点数据。
- **巡检 / 审计**：配置堡垒机或主机后一键执行，下载报告。
- **数据库迁移 / 数据清理**：配置源库与目标库后按表迁移；清理操作执行前务必先查看影响预览。

---

## 命令行模式（Linux）

适用于无图形界面的服务器环境。

### 安装

```bash
tar xvf JumpServerAssistant-linux-amd64-<version>_command.tar.gz
cd JumpServerAssistant-linux-amd64-<version>_command
```

### 配置

配置文件固定为数据目录下的 `config.yaml`：

```bash
mkdir -p ~/.local/share/JumpServerAssistant
```

```yaml
# ~/.local/share/JumpServerAssistant/config.yaml
notice: true
setting:
  base_url: ""          # 堡垒机站点地址
  access_key: ""        # AccessKeyID（管理员在 Web 个人信息中心 API Key 创建）
  access_secret: ""     # AccessKeySecret
  default_org_id: ""    # 默认组织 ID
```

### 命令一览

```bash
./assistant -h
```

```text
Available Commands:
  completion  Generate the autocompletion script for the specified shell
  export      授权明细导出
  help        Help about any command
  import      数据导入
  inspect     巡检
```

```bash
# 数据导入（xlsx）：user / host / device / database / cloud / web / perm
./assistant import -t user -f users.xlsx

# 授权明细导出（csv / xlsx，可指定组织与目录）
./assistant export -t xlsx -o 00000000-0000-0000-0000-000000000000 -d ./export

# 巡检（-mt 待巡检机器配置文件必填）
./assistant inspect -jc /opt/jumpserver/config/config.txt -mt ./config/machine-demo.yml
```

> CLI 的 `import` 支持 user / host / device / database / cloud / web / perm 七类；账号导入请在图形界面中使用。

---

## 兼容性

- JumpServer 企业版 **v3.10+ / v4.10+**
- 兼容 v4.10 网域接口
- 支持绿盟（NSFOCUS）堡垒机数据迁移
- 资产 / 账号密码迁移需在堡垒机侧设置 `SECURITY_VIEW_AUTH_NEED_MFA=false` 并重启服务
- 数据库迁移只迁移表结构与数据，不含索引、约束等对象
- 数据清理为不可逆操作，建议在正式环境执行前先使用影响预览核对

---

## 版本历史

版本号规则：`vYYYY.M.N`（年份.月份.第 N 个版本）。

### v2026.08.06 — 最新

- 修复数据清理不完全问题

### v2026.7.x

- **v2026.7.7**：优化数据库迁移
- **v2026.7.6**：资产导入支持追加更新；UI 优化
- **v2026.7.5**：UI 优化与图标统一；修复主机 / 网络设备导入记录混淆
- **v2026.7.4**：修复资产迁移协程竞态与 v3 登录失败；授权导入增加资产 / 用户 / 用户组 / 节点前置校验
- **v2026.7.3**：前端国际化与文案修复
- **v2026.7.2**：新增用户迁移；优化资产迁移速度；迁移用户手机号；资产迁移支持账号模板

### v2026.x

- **v2026.4.1**：稳定性与体验优化
- **v2026.1.1**：新增主机安全检查（废弃资产检测）

### v1.x

- **v1.4.1**：数据导入支持进度查看
- **v1.4.0**：新增系统巡检
- **v1.3.0**：新增账号导出；授权导出支持选定组织
- **v1.2.0**：新增账号批量导入；数据导入兼容「名称(ID)」字段格式
- **v1.1.0**：新增绿盟数据迁移；支持迁移资产授权用户及关联授权规则；迁移站点信息持久化；授权导出支持 Excel；兼容 v4.10 网域接口
- **v1.0.0**：支持同时迁移资产授权规则及授权用户；优化 AKSK 校验

### v0.2.x — 早期版本

- **v0.2.6**：用户导入支持设置用户来源；支持 Linux 命令行导入 / 导出
- **v0.2.5**：解决未忽略证书认证错误；优化数据导入与迁移兼容性
- **v0.2.4**：新增云服务资产导入
- **v0.2.3**：修复 v4 环境下带标签资产迁移失败问题
- **v0.2.2**：新增 Web 资产导入
- **v0.2.1**：修复资产迁移相关问题
- **v0.2.0**：支持资产迁移；兼容 v4

---

## Roadmap

- [x] 批量数据导入 / 导出
- [x] 资产 / 用户迁移（组织间 / 跨环境 / 友商迁移）
- [x] 设备巡检与资产审计
- [x] 数据库迁移与数据清理
- [x] 国际化与主题
- [ ] 更多友商数据迁移适配
- [ ] 定时巡检与告警通知
- [ ] 迁移任务编排与断点续传

> 欢迎在 [Issues](https://github.com/jumpserver-south/assistant-releases/issues) 中提交需求与建议。

---

## 反馈

我们欢迎使用反馈与改进建议：

1. 前往 [Issues](https://github.com/jumpserver-south/assistant-releases/issues) 提交，附上版本号、平台、复现步骤。
2. 在使用过程中有任何问题，欢迎在 Issues 评论区补充环境与日志信息。

---

JumpServerAssistant 由 [FIT2CLOUD 飞致云](https://www.fit2cloud.com/) 团队开发维护。飞致云旗下拥有 JumpServer（开源堡垒机）、DataEase（开源数据可视化分析平台）等知名开源项目。

- 产品官网：<https://www.jumpserver.org/>
- 在线文档与知识库：见应用内「关于我们」页
- 问题反馈：<https://github.com/jumpserver-south/assistant-releases/issues>

<p align="center">
  <sub>JumpServerAssistant · 让 JumpServer 运维更简单</sub>
</p>
