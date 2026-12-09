# IAM · Schema 设计

> **状态**：设计定稿，待实施
> **日期**：2026年12月9日
> **前置**：Base DN = `dc=vhengdata,dc=com`；slapd 2.6.10 运行于 `openldap1`（主机名待修正）

> **不重复通用内容**：目录结构原则、HR 字段映射模型、服务账号设计、离职禁用陷阱，
> 见 `D:/Git/wfbook/网络服务/Database/LDAP/LDAP.tex` 第 8 章。
> 本文只写**落到本公司的具体决策**：写死的 DN、字段映射、ACL、可直接执行的 LDIF。

---

## 1. 目录树（最终形态）

```
dc=vhengdata,dc=com
├── ou=People              # 在职员工；认证入口只指向这里
├── ou=Disabled            # 离职账号；保留不删除
├── ou=Groups              # 部门/岗位组（阶段 B 启用）
└── ou=ServiceAccounts     # 应用绑定账号
    ├── cn=cmdb-bind       # 只读，CMDB 登录校验用
    └── cn=hr-writer       # 预留，HR 上线后写 People/Disabled
```

与 wfbook 第 8 章一致，只是把 `dc=example,dc=com` 换成实际后缀，服务账号换成实际名字。

**阶段 A 建全部四个 ou 占位**，即使 Groups / hr-writer 暂时不用——以后加比现在加更麻烦（要动已经写入的 DN）。

## 2. 员工条目

### 2.1 objectClass

| objectClass | 来源 | 用途 |
|---|---|---|
| `top` | 必需 | |
| `inetOrgPerson` | RFC 2798 | `uid` / `cn` / `sn` / `mail` / `mobile` / `title` / `employeeNumber` / `userPassword` / `displayName` |
| `posixAccount` + `shadowAccount` | RFC 2307 | **暂不加**（2026-12-09 决定 SSH 不走 LDAP）；保留后期追加的可能，见第 7.1 节 |

### 2.2 CMDB `employees` → LDAP 属性映射

| CMDB 字段 | LDAP 属性 | 阶段 A | 说明 |
|---|---|---|---|
| （工号列） | `uid` + `employeeNumber` | ✅ | 不可变主键，纯数字 |
| `employee_name` | `cn` / `sn` / `displayName` | ✅ | 中文姓名不拆姓，`sn` 直接填全名 |
| （邮箱列） | `mail` | ✅ | |
| （手机列） | `mobile` | ✅ | |
| `company` | `o` | ✅ | **三个公司**用 `o` 属性区分，不建公司级 ou |
| `department` | `departmentNumber` + `ou`（成员属性） | ✅ | **部门经常变**，见下方专门说明 |
| `position` | `title` | ✅ | |
| `employment_status` | `ou=People` / `ou=Disabled` + `nsAccountLock` | ✅ | 见第 5 节 |
| `hire_date` | — | ❌ | 人事档案，留 CMDB；阶段 C 进 HR |
| `separation_date` | — | ❌ | 同上 |

### 2.4 三个公司 + 频繁变动的部门：只用属性，不建 ou 树

**用户确认（2026-12-09）：存在 3 个公司，每个公司下若干部门，且部门经常变动。**
这条约束直接决定了组织信息**绝不能进 DN**，只能放在条目的属性里：

| 方案 | 部门变动时 | 结论 |
|---|---|---|
| 公司/部门建成 ou（`uid=X,ou=研发部,ou=公司A,...`） | **要移动条目 → DN 变了** → 所有写死 DN 的 ACL、应用绑定配置全要改 | ❌ 部门经常变，这是灾难 |
| 公司/部门存属性（`o` + `departmentNumber` / `ou` 成员属性） | 只改两个属性值，DN 不动 | ✅ 采用 |

具体：

- **DN 永远只有一种形状**：`uid=<工号>,ou=People,dc=vhengdata,dc=com`，与公司、部门无关
- `o`：公司名（如 `公司A`），三选一
- `departmentNumber`：部门标识
- `ou`（作为 inetOrgPerson 的**成员属性**，不是容器）：可放部门中文名，
  这样认证时既能按 `o` 过滤公司，也能按 `ou` 过滤部门，但 DN 不受影响
- CMDB 的 `employees.department` 是中文 varchar，直接存进 `ou` 属性即可，**不需要中文 DN 转义**

**为什么这比「阶段 B 升格为 ou」的旧设想更激进**：旧设想假设组织架构稳定、部门是权威源；
现在部门本身经常变，把它放进 DN 的成本是每次调整都要迁移条目。
即使将来 HR 上线成为权威源，也应保持「组织信息在属性、DN 只用工号」这一条——
**这是唯一一个无论阶段怎么演进都不该改的决定。**

**如果将来真要按公司隔离目录**（例如三家公司数据不能互见），那才需要考虑按公司拆后缀或 ou，
属于架构级变更，届时单独评估；现阶段用一个后缀 + `o` 属性区分。

### 2.3 uid 规则

- **用工号（数字）**，不用姓名拼音、不用邮箱前缀
- 一旦写入不可更改——改名意味着所有系统的关联键要同步迁移
- 中文姓名放 `displayName`，登录框提示写「工号」

## 3. 服务账号

| 账号 | 权限 | 用途 |
|---|---|---|
| `cn=admin,dc=vhengdata,dc=com` | 读写全部 | 管理员，日常运维 |
| `cn=cmdb-bind,ou=ServiceAccounts,...` | 搜索 + bind 认证，**不能改任何条目** | CMDB 阶段 A 登录校验 |
| `cn=hr-writer,ou=ServiceAccounts,...` | 仅 `ou=People` / `ou=Disabled` 写 | 阶段 C 预留，现在不建条目 |

应用配置里只放 `cmdb-bind` 的 DN 与密码。**绝不把 `cn=admin` 的密码写进任何应用的配置文件**——这是最常见的 LDAP 误用。

## 4. ACL 设计

| 主体 | 权限 |
|---|---|
| 本机 root（EXTERNAL） | 管理 `cn=config` |
| `cn=admin` | 读写业务库全部 |
| `cn=cmdb-bind` | `ou=People` 搜索读 + bind 认证；`userPassword` 仅 auth、不可读 |
| 普通用户 | 改自己的 `userPassword`，不能读别人的 |
| 匿名 | 仅 bind 认证（`auth`），不读任何条目 |

> 具体 `olcAccess` 指令在实施时写，须先与 `slapcat -n 0 | grep olcAccess` 的现状对齐，
> 避免覆盖掉安装包自带的 CONFIG / frontend ACL。

## 5. 离职禁用（不是删除）

1. 把条目从 `ou=People` 移到 `ou=Disabled`（DN 变了，但 `uid` 不变）
2. 密码前加 `!` 前缀使其失效
3. 设置 `nsAccountLock: TRUE`
4. 应用的用户搜索 base 只指向 `ou=People`，离职用户在认证中心物理不可见

**禁止删除条目**——历史工单、资产领用记录都关联 `uid`，删了就断链。

> 详细原理与 Spring LDAP 代码见 `LDAP.tex` 第 8 章「离职禁用的关键陷阱」。

## 6. 建库 LDIF（阶段 A 可直接执行）

先用 `slappasswd` 生成 `cmdb-bind` 的密码哈希：

```bash
slappasswd -s '换成强密码'     # 输出 {SSHA}... ，填到下面 userPassword
```

`bootstrap.ldif`：

```ldif
dn: ou=People,dc=vhengdata,dc=com
objectClass: top
objectClass: organizationalUnit
ou: People
description: 在职员工；认证入口只指向本单元

dn: ou=Disabled,dc=vhengdata,dc=com
objectClass: top
objectClass: organizationalUnit
ou: Disabled
description: 离职账号；保留不删除

dn: ou=Groups,dc=vhengdata,dc=com
objectClass: top
objectClass: organizationalUnit
ou: Groups
description: 部门与岗位组；阶段 B 启用

dn: ou=ServiceAccounts,dc=vhengdata,dc=com
objectClass: top
objectClass: organizationalUnit
ou: ServiceAccounts
description: 应用绑定账号

dn: cn=cmdb-bind,ou=ServiceAccounts,dc=vhengdata,dc=com
objectClass: top
objectClass: organizationalRole
objectClass: simpleSecurityObject
cn: cmdb-bind
description: CMDB 登录校验专用；只读
userPassword: {SSHA}把 slappasswd 的输出粘到这里
```

执行：

```bash
ldapadd -x -D "cn=admin,dc=vhengdata,dc=com" -W -f bootstrap.ldif
```

验证：

```bash
ldapsearch -x -D "cn=cmdb-bind,ou=ServiceAccounts,dc=vhengdata,dc=com" -W \
  -H ldap://localhost -b "ou=People,dc=vhengdata,dc=com" "(objectClass=*)"
```

## 7. 后期扩展的决策记录

这三项在 2026-12-09 已定调，此处记录结论与「将来要做时具体改什么」，
避免届时重新论证。

### 7.1 SSH 接入 LDAP：暂不做，后期加**不难**

**结论：暂不走 LDAP。后期要加，不是推翻重来，只是增量改造。**

要加时改动量：

| 改动 | 工作量 | 说明 |
|---|---|---|
| 给员工条目补 `posixAccount` / `shadowAccount` | 批量 `'add' objectClass` + 三个属性 | `uidNumber` / `gidNumber` / `homeDirectory` 可由工号推算，用脚本批量加 |
| 服务器侧装 SSSD 并配 LDAP 源 | 每台一次，可用 Ansible 批量推 | 这正是 Ansible 迁到树莓派后要承担的典型任务 |
| PAM / nsswitch 切换到 SSSD | 同上 | 必须**保留一个本地 root 账号**作为 LDAP 不可达时的兜底 |

**现在做对的一件事**：DN 只含工号、不含部门/公司（第 2.4 节）。
这意味着将来加 `posixAccount` 只是给已有条目加属性，**不需要迁移任何条目**——
这正是「DN 稳定性」的价值兑现点。若当初把部门建进 DN，SSH 接入时就要连着做一次大迁移。

唯一需要提前想的是 **`uidNumber` 分配规则**：建议直接取工号（若工号是纯数字且 ≥ 1000），
避免再维护一张映射表。这条留到真正实施 SSH 时确认。

**与 UPS 编排的边界不变**：SSH 走 LDAP 只覆盖常规服务器；
UPS 编排涉及的节点在断电时仍需本地账号可登录——
「断电/断网时必须可用的组件不依赖在线认证」这条原则不因 SSH 接入而改变。

### 7.2 组织架构：三家公司、部门常变

已在第 2.4 节定案：**公司用 `o` 属性、部门用 `departmentNumber` / `ou` 属性，都不进 DN。**
不建公司级 ou，不建部门级 ou。

### 7.3 主从同步：暂不做，后期补

**结论：现阶段单节点，接受「LDAP 挂了全员登不上」的风险。后期做主从，届时记录方案。**

做主从前必须先解决的前提（按顺序）：

1. **先修主机名** `openladp1` → `openldap1`。复制拓扑里主机名会写进 `olcServerID`
   与 provider URL，改名要重建复制配置；
2. **先启用 TLS**。syncrepl 之间同步包含 `userPassword`，
   不能明文跨网传输——这是主从的前置条件，不是可选项；
3. **确认三台 LDAP 的部署位置**：至少要有一台不在会被 UPS 编排步骤 3 关掉的 VM 上，
   否则断电时统一认证与编排同时失效；
4. 再用 `syncrepl`（consumer/provider）做单向复制，或 `mirrorMode` 做双主；
   具体选型到时按当时的机器数量决定。

> 注意：第 3 条与 UPS 编排直接相关。**LDAP 若在 PVE 虚拟机上，断电编排关机时它会先死，
> 而 CMDB 等应用的登录此时都会失败**。当前可接受（断电时没人登录），
> 但若将来要求「断电过程中仍能登录看板」，就必须把一台 LDAP 放到不被编排关掉的机器上。

## 8. 遗留问题：`dc=nodomain` 残留

Directory Studio 的 Root DSE 下同时出现 `dc=vhengdata,dc=com` 与 `dc=nodomain`，
说明 `dpkg-reconfigure` 时旧库配置条目可能未清干净。核实：

```bash
sudo slapcat -n 0 | grep -E '^dn:|^olcSuffix:'
```

若确有 `{2}mdb` 的 `olcSuffix: dc=nodomain`，需按「停服务 → 删该 olcDatabase 条目 →
删对应库文件 → 重启」的顺序清理，**不要直接删目录**。
清理前先备份 `slapcat -n 0 > config-backup.ldif` 与整个 `/var/lib/ldap`。
