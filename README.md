# PHP 8.2.35 源码编译与多项目升级脚本

配合文章《PHP 8.2.35 源码编译与跨版本升级实战》使用。共 25 个脚本，覆盖 5 类系统：CentOS 7、Amazon Linux 2、Amazon Linux 2023、Alibaba Cloud Linux 3、Ubuntu 24.04。

所有脚本均为实际升级过程中使用的版本，去掉了公司、项目、域名等环境信息；不含任何自动上报或外部回传逻辑。

## 使用顺序

```bash
# 1. 只读探测，不修改系统
bash probe-centos7-quick.sh 2>&1 | tee /tmp/php-probe.log

# 2. 主安装（按系统选对应脚本）
bash php82-install-centos7.sh 2>&1 | tee /tmp/php82-install.log

# 3. 补装主脚本跳过或失败的扩展
bash php82-add-ext-centos7.sh

# 4. 对齐 session / igbinary 等运行状态
bash php82-postcheck.sh

# 5. 清理编译依赖；默认只打印，确认后再加参数删除
bash php82-cleanup-al2023.sh
```

## 脚本清单

### 探测（只读，约 10 秒）

| 脚本                         | 适用系统                  | 说明                                |
| -------------------------- | --------------------- | --------------------------------- |
| `probe-centos7-quick.sh`   | CentOS 7              | 速查版，输出约 40 行，适合通过 SSH 贴回判断        |
| `probe-centos7.sh`         | CentOS 7              | 完整探测，含 yum 源、SCL、fpm 配置与 nginx 用户 |
| `probe-amazonlinux2.sh`    | Amazon Linux 2        | 初版探测                              |
| `probe-amazonlinux2-v2.sh` | Amazon Linux 2        | 通用版探测，补充旧 PHP 不在 PATH 等场景         |
| `probe-al2023.sh`          | Amazon Linux 2023     | 含旧版 PHP 的 configure 参数与模块清单       |
| `probe-alinux3.sh`         | Alibaba Cloud Linux 3 | 关键库版本与端口占用                        |

### 主安装（源码编译 PHP 8.2.35 到独立前缀）

| 脚本                                 | 适用系统                  | 说明                               |
| ---------------------------------- | --------------------- | -------------------------------- |
| `php82-install.sh`                 | Amazon Linux 2        | 最初的版本，仅作参考                       |
| `php82-install-amazonlinux2.sh`    | Amazon Linux 2        | 专用版                              |
| `php82-install-amazonlinux2-v2.sh` | Amazon Linux 2        | 通用版，推荐使用                         |
| `php82-install-centos7.sh`         | CentOS 7              | 标准版，按旧版模块清单装扩展                   |
| `php82-install-centos7-full.sh`    | CentOS 7              | 全扩展版，旧版扩展多时使用                    |
| `php82-install-al2023.sh`          | Amazon Linux 2023     | 依赖最全，OpenSSL 3.0 无需补丁            |
| `php82-install-alinux3.sh`         | Alibaba Cloud Linux 3 | 通用版                              |
| `php82-install-alinux3-php56.sh`   | Alibaba Cloud Linux 3 | PHP 5.6 迁移专用，装全套扩展并扫描旧 mongo API |
| `php82-install-ubuntu2404.sh`      | Ubuntu 24.04          | apt 体系，fpm 默认 unix socket        |

### 补装与修复

| 脚本                            | 适用系统              | 说明                                     |
| ----------------------------- | ----------------- | -------------------------------------- |
| `php82-add-ext-al2023.sh`     | Amazon Linux 2023 | 补装 redis / mongodb / memcache / swoole |
| `php82-add-ext-centos7.sh`    | CentOS 7          | 同上，CentOS 7 版                          |
| `php82-add-swoole-centos7.sh` | CentOS 7          | 单独补装 swoole，含三档参数降级                    |
| `php82-fix-ext-ubuntu2404.sh` | Ubuntu 24.04      | 修复 ini 已写但 `.so` 缺失的扩展                 |

### 善后与工具链

| 脚本                             | 适用系统              | 说明                                      |
| ------------------------------ | ----------------- | --------------------------------------- |
| `php82-postcheck.sh`           | 通用                | 对齐 session 目录与 igbinary，按需重启 fpm        |
| `php82-cleanup-al2023.sh`      | Amazon Linux 2023 | 用 ldd 反查生成保护集，清理可删的 `-devel` 包          |
| `php82-composer-ubuntu2404.sh` | Ubuntu 24.04      | 给 8.2.35 安装 Composer，避免 shebang 走系统 PHP |

### PHP 7.4.34（带安全补丁）

| 脚本                            | 适用系统         | 说明                                                       |
| ----------------------------- | ------------ | -------------------------------------------------------- |
| `php74-install-ubuntu2404.sh` | Ubuntu 24.04 | 编译 PHP 7.4.34 到 `/usr/local/php-7.4.34`，监听 9002，与 8.2 并存 |
| `php74-build-ext.sh`          | Ubuntu 24.04 | 绕开 pecl，直接 `phpize + configure + make` 编译扩展              |
| `php74-fix-ext.sh`            | Ubuntu 24.04 | 盘点真实 `.so`、停用失效 ini、补装缺失扩展                               |

## 常用环境变量

| 变量             | 作用                              | 示例                      |
| -------------- | ------------------------------- | ----------------------- |
| `WEB_USER`     | 指定 php-fpm 运行用户，默认自动探测          | `WEB_USER=nginx`        |
| `FPM_PORT`     | 指定 fpm 监听端口，默认 9001（7.4 为 9002） | `FPM_PORT=9007`         |
| `SWOOLE_VER`   | 指定 swoole 版本                    | `SWOOLE_VER=5.1.7`      |
| `FORCE_PECL`   | 旧版没有的 PECL 扩展也全部编译              | `FORCE_PECL=1`          |
| `NO_FIX_REPO`  | 跳过仓库自动修复/健康检查                   | `NO_FIX_REPO=1`         |
| `PMC_OVERRIDE` | 强制指定 `pm.max_children`          | `PMC_OVERRIDE=20`       |
| `DRY_RUN`      | 预演，只看不改（PHP 7.4 脚本）             | `DRY_RUN=1`             |
| `REF_PREFIX`   | 扩展对齐的参照前缀（PHP 7.4 脚本）           | `/usr/local/php-8.2.35` |

## 注意事项

- 脚本会修改系统源、安装软件包、编译源码并写入 systemd 单元，请先在测试机或快照环境验证，再用于生产。
- 运行期间不要覆盖脚本文件本身，bash 按字节偏移读取脚本，中途改写会执行到错位内容。
- 清理脚本默认只输出检查结果，真正删除需要显式传入 `--remove-devel --yes`；不要改用 `dnf autoremove`。
- 新旧 PHP 并存依赖独立前缀与独立端口，切换前先确认 9001（或自定义端口）未被占用。
- 切换前对齐 fpm 运行用户、`session.save_path`、redis 的 igbinary 三项，否则会出现掉线或缓存时有时无。

## 免责声明

脚本按现状提供，不保证适用于所有环境。使用前请阅读脚本头部注释，确认目标系统、端口与用户符合自身情况。
