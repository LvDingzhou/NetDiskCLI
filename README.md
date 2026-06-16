# NetDiskCLI

统一管理百度网盘与夸克网盘的命令行工具。封装两个上游 CLI 项目，提供一致的操作接口。

## 上游引用

本项目依赖以下两个开源项目的预编译二进制：

| 网盘 | CLI 工具 | 仓库 | 说明 |
|------|----------|------|------|
| 百度网盘 | BaiduPCS-Go | [qjfoidnh/BaiduPCS-Go](https://github.com/qjfoidnh/BaiduPCS-Go) | Go 实现的百度网盘命令行客户端 |
| 夸克网盘 | kuake | [mouxangithub/kuake](https://github.com/mouxangithub/kuake) | Go 实现的夸克网盘命令行客户端 |

二进制文件不包含在本仓库中，需在新设备上手动下载放置。

## 目录结构

```
NetDiskCLI/
├── bin/                        # CLI 二进制（不提交 Git）
│   ├── BaiduPCS-Go
│   └── kuake
├── config/                     # 登录凭据（不提交 Git）
│   ├── baidupcs/
│   │   └── pcs_config.json
│   └── quark/
│       └── .env
├── tools/
│   └── cloud-drive             # 统一命令入口
├── staging/                    # 待上传暂存区
├── downloads/                  # 下载目录
└── logs/                       # 运行日志
```

## 在新设备上部署

### 1. 克隆仓库

```bash
git clone https://github.com/LvDingzhou/NetDiskCLI.git
cd NetDiskCLI
```

### 2. 下载 CLI 二进制

到上游仓库的 Releases 页面下载对应平台的二进制文件，放入 `bin/` 目录。

**百度网盘 — BaiduPCS-Go：**

```bash
# 从 https://github.com/qjfoidnh/BaiduPCS-Go/releases 下载最新版
# 例如 Linux amd64:
wget -O /tmp/baidupcs.zip https://github.com/qjfoidnh/BaiduPCS-Go/releases/download/<VERSION>/BaiduPCS-Go-<VERSION>-linux-amd64.zip
unzip /tmp/baidupcs.zip -d /tmp/baidupcs
cp /tmp/baidupcs/*/BaiduPCS-Go bin/
chmod +x bin/BaiduPCS-Go
```

**夸克网盘 — kuake：**

```bash
# 从 https://github.com/mouxangithub/kuake/releases 下载最新版
# 例如 Linux amd64:
wget -O /tmp/kuake.tar.gz https://github.com/mouxangithub/kuake/releases/download/<VERSION>/kuake_linux_amd64.tar.gz
tar xzf /tmp/kuake.tar.gz -C bin/ kuake
chmod +x bin/kuake
```

> 如果已有其他设备上的二进制（且平台相同），也可以直接 `scp` 过来。

### 3. 配置百度网盘登录

#### 获取 BDUSS 和 STOKEN

1. 用 Chrome 登录 `https://pan.baidu.com/`。
2. `F12` 打开开发者工具 → `应用/Application` → `存储/Storage` → `Cookie` → `https://pan.baidu.com`。
3. 复制 `BDUSS` 和 `STOKEN` 的值（只复制值，不要包含 `BDUSS=` 前缀）。

> 如果看不到 `STOKEN`：确认已登录百度网盘（不是百度首页），刷新后重试。也可在 `Network/网络` 面板中查看请求头的 Cookie。

#### 登录

```bash
cd /path/to/NetDiskCLI
export BAIDUPCS_GO_CONFIG_DIR="$PWD/config/baidupcs"

read -rsp "BDUSS: " BDUSS; echo
read -rsp "STOKEN: " STOKEN; echo
./bin/BaiduPCS-Go login -bduss="$BDUSS" -stoken="$STOKEN"
unset BDUSS STOKEN
```

#### 或从已有设备复制配置

如果另一台设备已经登录：

```bash
# 在已登录设备上
scp config/baidupcs/pcs_config.json <新设备>:/path/to/NetDiskCLI/config/baidupcs/
```

#### 验证

```bash
./tools/cloud-drive baidu user
# 应输出账号 UID 和用户名
```

### 4. 配置夸克网盘登录

#### 获取 __pus 和 __puus

1. 用 Chrome 登录 `https://pan.quark.cn/`。
2. `F12` 打开开发者工具 → `应用/Application` → `存储/Storage` → `Cookie` → `https://pan.quark.cn`。
3. 复制 `__pus` 和 `__puus` 的值。

#### 写入配置

```bash
cat > config/quark/.env << 'EOF'
KUAKE_PUS=不含__pus=前缀的值
KUAKE_PUUS=不含__puus=前缀的值
KUAKE_UPLOAD_PARALLEL=4
EOF
```

#### 验证

```bash
./tools/cloud-drive quark user
# 应输出 "success": true 和用户昵称
```

### 5. 设置文件权限

```bash
chmod 700 config config/baidupcs config/quark
chmod 600 config/baidupcs/pcs_config.json config/quark/.env 2>/dev/null || true
chmod +x tools/cloud-drive
```

### 6. 创建工作目录

```bash
mkdir -p staging downloads logs
```

## 常用命令

```bash
cd /path/to/NetDiskCLI

# 百度网盘
./tools/cloud-drive baidu user                          # 查看登录状态
./tools/cloud-drive baidu list /ScanNet                 # 列目录
./tools/cloud-drive baidu upload staging/data.tar /Dir  # 上传
./tools/cloud-drive baidu download /Dir/data.tar        # 下载

# 夸克网盘
./tools/cloud-drive quark user                          # 查看登录状态
./tools/cloud-drive quark list /ScanNet                 # 列目录
./tools/cloud-drive quark upload staging/data.tar /Dir/ # 上传（目录以/结尾）
./tools/cloud-drive quark download /Dir/data.tar ./     # 下载
```

## 常见问题

### 百度网盘

| 现象 | 处理 |
|------|------|
| 账号密码登录报 `50052` | 不是密码错误，改用 BDUSS + STOKEN |
| 显示未登录或 UID 为 0 | 重新获取两个值并登录 |
| 浏览器退出账号后失效 | 重新登录网页并更新凭据 |
| 上传中断 | 百度上传恢复能力有限，缩小分包后重试 |

### 夸克网盘

| 现象 | 处理 |
|------|------|
| `"success": false` | 重新获取 `__pus`、`__puus` |
| 能列目录但不能下载 | 改用浏览器请求头中的完整 Cookie |
| `.env` 修改后仍使用旧值 | 检查环境中是否残留 `KUAKE_COOKIE` |
| Cookie 突然失效 | 重新登录网页并更新 `.env` |

## 安全须知

- `config/` 下的凭据文件等同于账号登录状态，泄露可导致网盘被访问。
- 凭据文件已在 `.gitignore` 中排除，**绝不提交 Git**。
- Cookie / BDUSS / STOKEN 不得发送聊天或公开截图。
- 凭据不是永久有效；退出网页版、修改密码或触发风控后需重新配置。
- 换设备时可通过 `scp` 传输配置文件，但不要通过 Git 同步。

## 使用约定

- 大文件建议分成 5-10GB 的包，并生成 SHA256 校验。
- 百度上传不支持可靠断点续传，避免超大单文件。
- 确认上传成功并完成校验后，再删除本地文件。
