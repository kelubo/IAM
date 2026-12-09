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
| `posixAccount` + `shadowAccount` | RFC 2307 | **仅当 SSH 登录也要走 LDAP 时加**——待确认，阶段 A 不加 |

### 2.2 CMDB `employees` → LDAP 属性映射

| CMDB 字段 | LDAP 属性 | 阶段 A | 说明 |
|---|---|---|---|
| （工号列） | `uid` + `employeeNumber` | ✅ | 不可变主键，纯数字 |
| `employee_name` | `cn` / `sn` / `displayName` | ✅ | 中文姓名不拆姓，`sn` 直接填全名 |
| （邮箱列） | `mail` | ✅ | |
| （手机列） | `mobile` | ✅ | |
| `company` | `o` | ⏸ | 目前只有一家公司，可省略 |
| `department` | `departmentNumber` | ✅ | 阶段 A 用**字符串属性**存中文部门名，不建 ou 树 |
| `position` | `title` | ✅ | |
| `employment_status` | `ou=People` / `ou=Disabled` + `nsAccountLock` | ✅ | 见第 5 节 |
| `hire_date` | — | ❌ | 人事档案，留 CMDB；阶段 C 进 HR |
| `separation_date` | — | ❌ | 同上 |

**为什么部门阶段 A 用属性不用 ou 树**：CMDB 的 `department` 是中文 varchar，直接建 ou 需要中文 DN 转义，且部门调整要移动条目。阶段 A 只需要认证，用 `departmentNumber` 存字符串即可；等阶段 B 组织架构以 LDAP 为权威源时，再决定要不要升格为 ou。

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

## 7. 待确认

| 项 | 影响 |
|---|---|
| SSH 登录是否走 LDAP（SSSD） | 决定要不要加 `posixAccount` / `shadowAccount` |
| 是否多公司 / 多级部门 | 决定 `ou` 树要不要分层 |
| 高可用（单点挂了全员登不上） | 决定要不要做主从复制 |

## 8. 遗留问题：`dc=nodomain` 残留

Directory Studio 的 Root DSE 下同时出现 `dc=vhengdata,dc=com` 与 `dc=nodomain`，
说明 `dpkg-reconfigure` 时旧库配置条目可能未清干净。核实：

```bash
sudo slapcat -n 0 | grep -E '^dn:|^olcSuffix:'
```

若确有 `{2}mdb` 的 `olcSuffix: dc=nodomain`，需按「停服务 → 删该 olcDatabase 条目 →
删对应库文件 → 重启」的顺序清理，**不要直接删目录**。
清理前先备份 `slapcat -n 0 > config-backup.ldif` 与整个 `/var/lib/ldap`。
