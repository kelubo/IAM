# IAM · 统一身份与认证体系

> **状态**：规划阶段，尚未实施。
> **创建日期**：2026年12月9日

## 这是什么

公司内部各系统（CMDB、FSU、UPS 编排、未来的 HR 等）目前各自维护用户账号与密码，
存在三个现实问题：

1. **账号分散**——每个人在每套系统都有一份账号，改密码要改 N 处
2. **离职不断权**——员工离职后，没人记得去每套系统逐一停用，账号长期残留
3. **重复建设**——每个系统都要自己写登录、改密、找回密码的逻辑

本项目引入 **LDAP 目录服务**作为统一身份认证基础设施：

- 账号与密码**只存一处**
- 改密码、停用账号**一次生效**
- 各系统登录时向 LDAP 校验，不再自己存密码
- 为后期 **HR 系统**预留位置：HR 成为人事权威源，LDAP 承担「身份目录」的翻译层

**项目命名说明**：叫 `IAM`（Identity and Access Management）而非 `LDAP`，
是因为 LDAP 只是当前的**技术选型**，而项目真正的范围是「统一身份体系」，
将来可能扩展到 SSO、OAuth、单点登录等。技术会换，目标不会。

## 一句话边界

**LDAP 管「你是谁」，应用管「你能做什么」。**

这是本项目最重要的一条原则，所有设计决策都由它推导。详见
[`docs/架构设计.md`](docs/架构设计.md)。

## 文档

| 文件 | 内容 |
|---|---|
| [`docs/架构设计.md`](docs/架构设计.md) | 核心边界、三阶段演进、数据流向、各系统接入原则 |
| `docs/schema设计.md` | 目录树结构、对象类、属性映射〔待实施时写〕 |
| `docs/系统接入指南.md` | 各系统具体怎么接〔待实施时写〕 |

## 相关系统

| 系统 | 位置 | 与本项目的关系 |
|---|---|---|
| **CMDB** | `D:/Git/Projects/CMDB` | 现含 `employees`（人事档案）与 `sys_user`（登录账号），是本项目首要改造对象 |
| **FSU** | `D:/Git/Projects/FSU` | 监控系统，将来接 LDAP 登录 |
| **UPS 编排** | `D:/Git/Projects/FSU/ups-orchestrator` | **不接 LDAP**，理由见架构设计「离线优先」一节 |
| **HR 系统** | 未来 | 将成为人事数据权威源，向 LDAP 同步 |

## 通用技术文档

LDAP 的安装、配置、排错等**与具体项目无关**的内容，放在知识库：

> **`D:/Git/wfbook/网络服务/Database/LDAP/`**
> - `LDAP.tex` — 书稿（1116 行）：基础概念、安装、配置、目录设计、ACL、安全、故障排查、完整演练，
>   以及第 8 章「LDAP 与 HR / 业务系统集成方案」（职责边界与数据分层、服务账号设计、
>   **离职禁用的关键陷阱**、存量用户迁移与切换路线、一致性/高可用/审计），
>   第 9 章「管理工具与 Web 界面」（Directory Studio / LAM / phpLDAPadmin 选型与操作）
> - `OpenLDAP/OpenLDAP.md` — OpenLDAP 手册级笔记（约 2.1 万行）

**注意**：该文档第 8 章已覆盖与本文档相近的主题，**且细节更充分**。
本项目文档只记录**本公司特有的决策**（选型、命名规则、具体系统接入、阶段计划），
通用原理不在此重复，引用知识库即可。

判断标准：**换一台机器还成立 → wfbook；只在本公司成立 → 本仓库。**

## 当前状态

- [x] 架构边界确定（认证 vs 授权分离）
- [x] 三阶段演进路线确定
- [x] LDAP 实现选型：**OpenLDAP**（`slapd 2.6.10+dfsg-1ubuntu5`，2026-12-09 已装好并可运行）
- [x] Base DN 已改为 **`dc=vhengdata,dc=com`**（2026-12-09 12:56 验证通过）
- [x] 主机名修正为 `openldap1`
- [x] schema 设计（`docs/schema设计.md`）
- [x] CMDB 现有登录方式核实（`docs/架构设计.md` 4.1.1）
- [x] 管理界面选型：Apache Directory Studio（见 `LDAP.tex` 第 9 章），已连上
- [ ] TLS 启用（当前仅 `ldap:///` + `ldapi:///`，密码明文传输——**用户明确暂缓**；**注意：阶段 A 的前置依赖**）
- [ ] 建库 L4 + ACL（L5）
- [ ] CMDB 阶段 A 改造（C1→C5，见待办清单）

**所有待办与阻塞关系集中见 [`docs/待办清单.md`](docs/待办清单.md)。**
本项目当前**暂缓推进**——用户优先处理 CMDB 其他紧急调整。

## 环境实况（2026-12-09）

```
root@openladp1:~# systemctl status slapd
  slapd 2.6.10+dfsg-1ubuntu5
  -h "ldap:/// ldapi:///"
  Active: active (running) since Wed 2026-12-09 10:44:57 CST
```

### 核实结果（2026-12-09 11:44）

```
olcDatabase={1}mdb,cn=config
olcDbDirectory: /var/lib/ldap
olcSuffix: dc=nodomain

# 数据库内容：只有一条根节点
dn: dc=nodomain
objectClass: top / dcObject / organization
o: nodomain
dc: nodomain
creatorsName: cn=admin,dc=nodomain

# ldapsearch -x -H ldap://localhost -b "" -s base
# → RootDSE，result: 0 Success
```

三点要注意：

1. **没有 `ldaps:///`**，也没有 StartTLS——目前所有 bind 密码明文过网。生产前必须补。
2. **Base DN 不是空的，但是 `dc=nodomain`**——这是 Debian/Ubuntu 安装向导在域名留空时的
   自动兜底值，属占位符，**生产前必须改**。好在库里目前**只有根节点一条记录**，
   现在改代价最小：每多接一个系统，就多一处 DN 要跟着迁移。

   改法：`dpkg-reconfigure slapd`，DNS domain name 填公司正式域名，
   「Move old database files before creating new ones?」选 **Yes**（旧库会被挪到备份位置）。
   **注意**：改完 RootDN 会变成 `cn=admin,<新后缀>`，RootPW 也要重设。

   **不建议将就 `dc=nodomain`**：所有 DN、服务账号绑定 DN、ACL 里的 `by dn.exact=...`、
   以及后续 HR 系统的数据映射都会写死这个后缀，将来迁移是全局改动。

   **已确认（2026-12-09）：公司域名 `vhengdata.com`，Base DN 定为 `dc=vhengdata,dc=com`。**
3. **主机名 `openladp1`**：`ladp` 应为 `ldap`。趁现在改比部署完再改便宜得多
   （改主机名后证书、Kerberos 主体、客户端配置都要跟）。

### 后缀与 DNS 是两回事（「内网能不能用」的回答）

**能。`dc=vhengdata,dc=com` 只是目录树的命名，LDAP 客户端不会去解析 `vhengdata.com`。**

| 项目 | 值 | 依赖 DNS 解析吗 |
|---|---|---|
| Base DN（目录后缀） | `dc=vhengdata,dc=com` | **不依赖**——纯字符串标识，写在哪都能用 |
| 客户端连接地址 | `ldap://192.168.4.x`（或 `ldap://ldap01.vhengdata.com`） | 用 IP 不依赖；用域名时需内网 DNS 有该 A 记录 |
| TLS 证书主机名 | 以后启用 `ldaps:///` 时，证书 CN/SAN 要匹配连接地址 | 依赖（所以主机名要先改对） |

推论：

- 内网完全不通公网也无所谓，`dc=vhengdata,dc=com` 照样 bind、照样 search；
- 用公司注册的公网域名作 LDAP 后缀是**标准做法**（AD 同样推荐），
  不存在「公网域名在内网用不了」的问题——因为后缀压根不走 DNS；
- 真正需要内网 DNS 的只有**连接地址**：若希望客户端写域名而非 IP，
  在内网 DNS 加一条 `ldap01.vhengdata.com → LDAP 服务器内网 IP` 的 A 记录即可；
- **两级后缀足够**，不要为了「留扩展空间」擅自改成 `dc=corp,dc=vhengdata,dc=com`——
  层级一旦写入所有 DN，日后更难改。

### 重新配置 slapd：交互问题逐题答案（2026-12-09）

执行 `sudo dpkg-reconfigure slapd` 时，机器未装 dialog 会回退到 Readline 文本前端，
提示 `debconf: unable to initialize frontend: Dialog` 属正常现象，功能一致，继续即可。

| # | 问题 | 答案 | 说明 |
|---|---|---|---|
| 1 | Omit OpenLDAP server configuration? | **`no`** | 选 yes 会跳过全部配置，不建库——直接回车有风险，要明确输入 no |
| 2 | DNS domain name | `vhengdata.com` | 生成后缀 `dc=vhengdata,dc=com` |
| 3 | Organization name | `vhengdata` | 只填 `o=` 属性，影响不大 |
| 4 | Administrator password | （设强口令） | RootDN 密码，屏幕不回显属正常 |
| 5 | Confirm password | （重复一遍） | |
| 6 | Database backend to use | `MDB` | 新版通常只有 MDB 一个选项 |
| 7 | Remove database when slapd is purged? | `no` | 卸载时不删数据，保险 |
| 8 | Move old database files before creating new ones? | **`yes`** | **关键**：把旧 `dc=nodomain` 库挪走，否则新后缀可能建不起来 |

验证：

```bash
sudo ldapsearch -x -H ldap://localhost -b "dc=vhengdata,dc=com" -s base "(objectclass=*)"
sudo slapcat -n 0 | grep -i "olcSuffix\|olcRootDN"
```

期望看到 `dn: dc=vhengdata,dc=com` 与 `olcSuffix: dc=vhengdata,dc=com`。

### 验证结果（2026-12-09 12:56，已通过）

`dpkg-reconfigure slapd` 逐题按上表作答后：

```
ldapsearch -x -H ldap://localhost -b "dc=vhengdata,dc=com" -s base
→ dn: dc=vhengdata,dc=com / o: vhengdata / dc: vhengdata
→ result: 0 Success，numEntries: 1

slapcat -n 0 | grep -i "olcSuffix\|olcRootDN"
→ olcSuffix: dc=vhengdata,dc=com
→ olcRootDN: cn=admin,cn=config                    ← config 库（{0}config）的 RootDN
→ olcRootDN: cn=admin,dc=vhengdata,dc=com          ← 业务库（{1}mdb）的 RootDN
```

两处 `olcRootDN` 不冲突：前者管 `cn=config` 配置库（本机 root 走 EXTERNAL 认证），
后者管业务目录（日常增删改查用它）。业务库 RootDN 已随后缀自动更新为 `cn=admin,dc=vhengdata,dc=com`。

### 救急通道：忘了 RootPW 也能改配置

即使 RootPW 丢失，只要能 `sudo` 到 root，就能走 `ldapi:///` 的 EXTERNAL 认证直接改 `cn=config`：

```bash
sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f change.ldif
sudo slapcat -n 0 | grep -i rootpw    # 看是否已设 RootPW（哈希形式）
```

依据是 `olcDatabase={0}config,cn=config` 里的这条 ACL：
`by dn.exact=gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth manage`。
即本机 root 进程通过 Unix socket 有权管理配置——这也是「不开放 ldaps 时仍能安全运维」的临时手段。
