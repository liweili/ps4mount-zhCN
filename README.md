# PS4Mount 简体中文版

本项目是 [gasb07/ps4mount](https://github.com/gasb07/ps4mount) 的**非官方简体中文汉化分支**，基于上游 **v0.8.0**（提交 `d6e444c`）。

中文版直接修改并构建源代码，不对成品 ELF 进行二进制补丁。网页面板、PS5 通知、接口提示和项目文档已汉化；挂载、游戏注册、PKG 处理逻辑以及 Web API 协议保持与上游一致。运行日志保留英文，便于排查问题和向上游反馈。

- 中文版项目：https://github.com/liweili/ps4mount-zhCN
- 中文版下载：https://github.com/liweili/ps4mount-zhCN/releases
- 上游项目：https://github.com/gasb07/ps4mount
- 当前中文版本：`0.8.0-zhCN.1`

> [!CAUTION]
> **PS4Mount 仍在开发中，使用风险由您自行承担。**
>
> 在某些主机和固件上，它仍可能导致系统报告**数据库已损坏**。发生这种情况时，主机会在下次启动时重建数据库；由 PS4Mount 添加的游戏可能暂时从游戏库消失，直到再次运行 PS4Mount；您可能还需要重启主机才能摆脱反复出现的错误提示。强制重启可能丢失尚未保存的数据。
> 使用 PS4Mount 前，请先将**存档备份到 USB 驱动器**，并在遇到问题时[附上日志反馈](#反馈问题)。

> [!WARNING]
> **PS4Mount 运行时，绝不要让主机进入待机模式。** 加载 PS4Mount 后进入待机可能损坏 PS5 系统软件，导致主机要求重新安装系统软件，而重新安装会**清除主机上的全部数据**。请改为关闭主机（**电源 > 关闭 PS5**），或先在网页面板中点击**停止（待机前使用）**，卸载全部游戏并停止 PS4Mount。
>
> PS5 还会在一段时间未使用后自动进入待机，因此使用 PS4Mount 前必须关闭自动待机；每次重新安装系统软件后也要重新检查，因为该功能会恢复开启：
> 1. 进入**设置 > 系统 > 省电 > 设定 PS5 进入待机模式的时间**。
> 2. 将**播放媒体时**和**玩游戏时**都设为**不进入待机模式**。

PS4Mount 可在已破解并支持 fake PKG 的 PS5 上，直接运行 USB 驱动器中的 PS4 游戏，无需将游戏安装到主机存储。

把游戏及其更新、附加内容的 `.pkg` 文件放到 USB 驱动器，连接主机并加载 `ps4mount.elf`。PS4Mount 会扫描 PKG、将游戏添加到主屏幕，并直接从驱动器运行。游戏和更新 PKG 不会复制到主机存储；在主机上删除游戏也只会将其从游戏库移除，不会删除驱动器中的 `.pkg`。

![PS4Mount 图标](assets/icon0.png)

## 截图

以下截图来自上游项目，仅用于说明功能；中文版实际界面以中文显示。

PS4Mount 扫描 USB 驱动器时，主屏幕会显示通知：

![PS5 主屏幕上的扫描通知](docs/notifications.png)

可从**媒体**标签页打开网页面板：

![PS4Mount 网页面板](docs/web-panel.png)

## 功能

- 扫描任何已连接 USB 驱动器的根目录或设置中指定的文件夹，识别 PS4 fake PKG（游戏、更新和附加内容）。
- 将游戏连同图标、名称和更新版本添加到 PS5 主屏幕。
- 自动应用更新：把更新 `.pkg` 与游戏放在驱动器上即可识别。
- 安装附加内容（DLC），支持含内容的 DLC 和仅解锁的 DLC。可通过游戏标题 ID 或游戏声明的附加内容 ID 匹配，因此同游戏其他地区的 DLC 也可使用。
- 支持分组添加大量游戏，避免包含数十个游戏的驱动器使主机过载。
- 游戏和更新直接从驱动器运行，不占用主机内部存储。
- 默认由系统将附加内容从驱动器复制并安装到内部存储，使其显示在游戏和系统存储页面中；也可在设置中关闭复制，直接从驱动器使用。
- 从 PS5 删除游戏只会将其从游戏库移除，绝不会删除 `.pkg`。
- 扫描、添加、移除和 DLC 安装过程中显示中文通知。
- 提供中文网页面板，并在 PS5 的**媒体**标签页中显示 **PS4Mount 中文版**入口，可查看游戏、启动游戏或管理游戏库。

## 使用要求

- 一台已破解且支持 fake PKG 的 PS5，例如使用 etaHEN 与 kstuff。
- 支持 fake PKG 的固件。6.00 及以上使用系统常规注册方式（有用户报告 6.50 可用，上游在 13.20 测试）。低于 6.00 时，常规方式曾导致主机报告数据库损坏（5.50），因此 PS4Mount 会逐个注册游戏（已确认 5.50 可用）；如果固件缺少所需功能，则不会添加游戏。启动通知和日志会说明使用的模式。
- 监听 **9021** 端口的 ELF 加载器，用于发送 payload。
- 可选：可读取内核日志，即运行监听 3232 端口的 **klogsrv**，或确保没有其他 payload 读取 `/dev/klog`。PS4Mount 利用系统日志更快发现游戏启动和删除确认；没有它，游戏仍可启动和删除。
- 格式化为 **exFAT** 的 USB 驱动器。
- PS4 **fake** PKG（游戏，以及可选的更新和附加内容）。不支持零售 PKG。
- 避免使用把补丁、DLC 或更新合并进游戏本体的 PKG，这类文件可能无法工作。请使用原始游戏 PKG，并将更新与 DLC 保持为独立 `.pkg` 文件。

## 使用方法

从中文版 [Releases](https://github.com/liweili/ps4mount-zhCN/releases) 下载 `ps4mount.elf`，或[自行构建](#构建)。

> [!IMPORTANT]
> **从配置了文件夹列表的 0.7.x 升级？** 自 0.8.0 起，PS4Mount 不再把游戏移动到 `ps4` 文件夹，而是直接从每个 PKG 所在文件夹使用；只有该文件夹仍在扫描列表中时才能找到游戏。旧版本允许在添加新游戏时替换列表中的路径；现在，移除某个路径后，该路径中的游戏会停止工作。
>
> 建议：打开**设置**，在“PKG 扫描文件夹”中只保留 `/` 并保存。系统会扫描驱动器的所有文件夹，并向下递归最多 8 层，因此无论游戏位于何处都能找到。旧版本已经移动到 `ps4` 文件夹中的游戏仍可继续使用。

1. 将 PS4 游戏 `.pkg`（以及可选的更新和 DLC `.pkg`）复制到 USB 驱动器**根目录**。文件名不限。
2. 将驱动器连接到 PS5。
3. 把 `ps4mount.elf` 发送到 ELF 加载器（端口 9021）。每次主机开机后都要重新加载，也可将其加入破解环境自动加载的 payload 列表。
4. 等待中文通知，例如：
   - `正在扫描 usb0 中的 PS4 游戏……`
   - `usb0：找到 2 个 PS4 游戏，其中 2 个为新增或已更新`
   - `正在添加 1/2：<游戏名称>（CUSAxxxxx）`
   - `<游戏名称> 已准备就绪，可以游玩`
5. 从主屏幕启动游戏。

PS4Mount 不会主动移动 PKG：游戏、更新和 DLC 均从各自所在位置使用，文件名不限。列表中的每个文件夹都会连同子文件夹一起扫描，最多向下 8 层；`ps4` 文件夹也始终会被扫描，以兼容旧版本整理过的游戏：

```text
/ps4/CUSAxxxxx/app.pkg                          游戏
/ps4/CUSAxxxxx/patch.pkg                        更新（可选）
/ps4/CUSAxxxxx/addcont/CUSAyyyyy/<LABEL>/ac.pkg 附加内容（可选）
```

只有游戏的附加内容也安装完成后，游戏才会报告为可游玩。启用 DLC 内部复制时，面板会显示**正在安装附加内容**，直到复制完成；系统逐个复制并显示自己的通知。如果某个 DLC 对应的游戏不在同一驱动器上，该 DLC 会等待，直到游戏所在驱动器连接后再安装。扫描通知会显示等待中的 DLC 数量。

以后要添加游戏，只需把 `.pkg` 复制到驱动器中任一受扫描的文件夹。

### 网页面板

打开 PS5 **媒体**标签页中的 **PS4Mount 中文版**，或在同一网络中的任意设备上访问 `http://<PS5 IP>:8770`。面板会显示已连接驱动器上的所有游戏及其状态：

| 状态 | 含义 |
| --- | --- |
| 可游玩 | 已在游戏库中，可以启动 |
| 运行中 | 游戏当前已打开 |
| 不在游戏库 | 已从游戏库移除，`.pkg` 仍在驱动器上 |
| 正在添加 | 正在添加到游戏库 |
| 主机已安装 | 主机上存在正常安装的同一游戏，PS4Mount 不会改动它 |
| 其他驱动器 | 同一游戏还位于另一个已连接驱动器，当前使用另一个副本 |

主要按钮：

- **从游戏库移除**：从主屏幕移除游戏，保留驱动器中的 `.pkg`。
- **移回 PKG**：把游戏的 `.pkg` 文件移回其原始位置；游戏仍可从该位置使用（详见[移回 PKG](#移回-pkg)）。
- **添加到游戏库**：重新添加已移除的游戏。
- **扫描游戏**：立即扫描驱动器并显示每个驱动器找到的游戏数量。
- **设置**：调整扫描、分组和 DLC 选项。
- **日志**：查看 PS4Mount 运行日志。
- **停止（待机前使用）**：卸载全部游戏并停止 PS4Mount。如果有游戏正在运行，需要先关闭游戏。重新加载 PS4Mount 前，这些游戏无法启动。

### 设置

![PS4Mount 设置](docs/settings.png)

| 设置 | 默认值 | 含义 |
| --- | --- | --- |
| PKG 扫描文件夹 | `/` | 相对于每个驱动器的扫描文件夹，每行一个。`/` 表示根目录。`ps4` 文件夹用于兼容已经整理过的游戏，无需单独列出。 |
| 分组添加新游戏 | 开启 | 大量新游戏按组添加，而不是连续逐个添加，以提高游戏较多时的系统稳定性。 |
| 每组游戏数量 | 5 | 每组包含 1 至 50 个游戏。 |
| 安装附加内容（DLC） | 开启 | 处理并安装附加内容 `.pkg`。关闭后保留 DLC 原状，不进行安装。 |
| 将附加内容复制到内部存储 | 开启 | 由系统将 DLC 安装到内部存储。关闭后直接从驱动器使用（每款游戏最多约 29 个含内容的 DLC）；关闭时会卸载已复制的 DLC。 |

设置页还提供**移回所有游戏**功能。配置保存在 `/data/ps4mount/config.txt`。

面板没有密码，同一局域网内的任何人都能访问，请仅在可信网络中使用。

### 移除游戏

通过 PS5 主屏幕的“选项 > 删除”、系统“设置 > 存储”，或面板中的**从游戏库移除**删除游戏，只会将其从游戏库移除，不会删除驱动器上的 `.pkg`。重新连接驱动器或点击**添加到游戏库**后，游戏会恢复。

如果希望彻底删除游戏，请在电脑上删除驱动器中对应的 PKG 文件或旧版组织目录 `/ps4/CUSAxxxxx`。

### 移回 PKG

对于旧版本整理到 `ps4/CUSAxxxxx` 的游戏，PS4Mount 会在驱动器上的 `ps4/CUSAxxxxx/origin.txt` 中记录每个 `.pkg` 的原始文件夹和文件名。对单款游戏点击**移回 PKG**，或在设置中点击**移回所有游戏**，可撤销这种移动：

- 游戏先从游戏库移除；多款游戏会像添加时一样分组处理。
- 游戏、更新、保留的旧更新和全部 DLC 会按原始文件名移回原始文件夹。不存在的文件夹会重新创建；如果目标文件已存在，不会覆盖，而是在名称后添加 ` (1)`。
- 0.5.0 之前的版本没有原始位置记录，文件会移到驱动器根目录，命名为 `CUSAxxxxx - <游戏> - game.pkg`、`... - update.pkg` 和 `... - <DLC 标签>.pkg`。
- PS4Mount 为游戏创建的辅助文件会被清理；只删除空文件夹，绝不删除 `.pkg`。

移回后，如果目标文件夹仍在扫描列表中，下次扫描会从该位置重新添加游戏。如果只是想让游戏暂时不显示在游戏库中，请使用**从游戏库移除**。

## 使用须知

- 每次开机后尽快加载 PS4Mount。未运行时，主机可能看不到这些 PKG 并隐藏游戏；再次运行后会恢复。
- 游戏运行时不要拔出驱动器。
- **同时连接两个或更多驱动器可能使整个主机界面变慢**（主屏幕、控制中心、游戏中心），即使不运行 PS4Mount 也可能发生。每增加一个驱动器或分区，系统检查存储设备的频率都会增加。带额外分区的驱动器（例如多启动工具创建的启动分区）会被视为多个设备。界面变慢时，建议只保留一个单分区驱动器。
- 对于带更新的游戏，游戏库和 PS5 自己的“已安装”通知可能显示游戏本体 PKG 的版本（例如 01.00）；实际运行时会应用更新，网页面板会显示更新版本。
- 主机上已通过正常方式安装的游戏不会被修改，其驱动器上的 DLC 也不会由 PS4Mount 安装。
- **同一游戏位于两个驱动器：**首先添加该游戏的驱动器会继续提供游戏，即使另一个驱动器有更新版本或更新 PKG。面板会把另一个副本标为**其他驱动器**。要切换副本，请先移除第一个驱动器上的游戏 PKG。同一驱动器存在多个版本时，使用最高版本。
- **PS4Mount 运行时请勿使用待机模式**（见顶部警告）。待机可能损坏系统软件；唤醒后，未关闭的游戏也可能因驱动器断电而卡死。
- **附加内容超过约 29 个的游戏：**运行游戏时，主机会为游戏、更新和每个 DLC 使用两个虚拟设备，因为 PS4 PKG 的外层文件系统中还包含实际内容文件系统。主机共有 64 个此类设备，因此一款运行中的游戏最多使用约 30 个 PKG，即游戏本体、更新和约 29 个 DLC。DLC 更多的游戏（例如有 35 个 DLC 的《文明 VII》）仍可启动，但只能看到按标签字母顺序排列的前一部分 DLC。这是主机本身的限制，正常安装的游戏也一样；它不限制游戏库中的游戏数量。
- 如果游戏刚添加后无法启动，请再启动一次。可在面板的**日志**中查看具体原因。

## 反馈问题

如果中文版出现翻译或显示问题，请在[中文版 Issues](https://github.com/liweili/ps4mount-zhCN/issues) 中反馈。如果问题也存在于上游英文版，可向上游提交问题。无论反馈到哪里，请尽量提供：

1. **PS4Mount 版本**：显示在网页面板顶部和启动通知中。
2. **PS5 固件**、**破解/HEN**及加载的每个 **payload**，包括版本。
3. 是否运行 **klogsrv**。
4. **游戏信息**：名称、标题 ID（`CUSAxxxxx`），以及是否有更新和 DLC。
5. **驱动器信息**：连接数量、格式（exFAT）及分区数量。
6. **问题经过**：操作步骤、预期结果，以及主机上显示的确切消息或错误代码。
7. **日志**：打开网页面板并点击**日志**复制文本，或通过 FTP 下载 `/data/ps4mount/log.txt`，包含问题发生前后的部分。

请勿附加 `.pkg` 文件或其下载链接。

## 工作原理

在 PS5 上安装 PS4 PKG，通常主要是把 PKG 字节复制到 `/user/app/<TITLE_ID>/app.pkg`，再生成一些元数据。PS4Mount 跳过了 PKG 复制：

1. 根据 PKG 本身生成安装后所需的文件：`app.json`、`app.pbm`、`app.xml`、`patch.*`、PlayGo 记录（`/user/playgo/...`、`/system_data/playgo/<TITLE_ID>/pfs.pbm`）、应用元数据，以及从 PKG 解密的 fake license（`.rif`/`.idx`）。
2. 游戏文件位于内部目录 `/system_data/ps4mount/app/<TITLE_ID>`，更新位于 `/system_data/ps4mount/patch/<TITLE_ID>`。其中 `app.pkg` 和 `patch.pkg` 是指向驱动器上 PKG 的符号链接。该目录通过 `nullfs` 挂载到 `/user/app/<TITLE_ID>` 和 `/user/patch/<TITLE_ID>`，而不是直接把整个驱动器挂载到这些位置。
3. 请求系统注册游戏（`sceAppInstUtilAppInstallAll`），将其加入游戏库并刷新主屏幕。PS4Mount 不直接写入系统数据库。
4. 从主机删除游戏只能删除链接，无法删除 PKG。删除界面打开时（主屏幕或“设置 > 存储”），PS4Mount 还会暂时卸载游戏目录，使系统能够正常移除 `/user/app/<TITLE_ID>`。

状态和日志保存在 `/data/ps4mount/`。媒体标签页快捷方式的标题 ID 为 `PMNT00001`，目录为 `/user/app/PMNT00001`。

## 构建

构建依赖：位于 `/opt/ps5-payload-sdk` 的 [PS5 Payload SDK](https://github.com/ps5-payload-dev/sdk)（也可通过 `PS5_PAYLOAD_SDK` 指定路径）、`xxd` 和 bash。

```sh
./build.sh          # 生成 build/ps4mount.elf
```

加密、安装文件生成和 `param.sfo` 解析等单元测试可直接在电脑上运行，不需要 PS5 或 Payload SDK：

```sh
bash test/run.sh
```

GitHub Actions 会在每次构建前运行测试。

可选工具：

```sh
python3 tools/make_icon.py                                 # 重绘 assets/icon0.png（需要 Pillow）
python3 tools/gen_keys.py <LibOrbisPkg>/LibOrbisPkg/Util/Keys.cs   # 重新生成 src/keys.h
```

### 发布

GitHub Actions（`.github/workflows/build.yml`）使用 `SDK_VERSION` 指定的 PS5 Payload SDK 版本，在每次 push 和 pull request 时构建，并保留 `ps4mount.elf` 构建产物。

发布新版本：

1. 修改 `src/main.c` 中的 `#define VERSION "PS4Mount X.Y.Z"` 并提交。
2. 创建并推送与版本完全一致的标签：

```sh
git tag vX.Y.Z
git push origin vX.Y.Z
```

例如中文版本 `0.8.0-zhCN.1` 对应标签 `v0.8.0-zhCN.1`。工作流会检查标签与 `VERSION` 是否匹配，构建 payload，并创建附带 `ps4mount.elf` 与 SHA-256 校验文件的 GitHub Release。

| 路径 | 内容 |
| --- | --- |
| `src/main.c` | 守护进程：驱动器扫描、注册、挂载、klog 事件和面板操作 |
| `src/pkg.c` | PKG 读取和 fake-key 条目解密 |
| `src/build.c` | 安装文件生成器（app/patch 元数据、PlayGo 记录和许可证） |
| `src/db.c` | 游戏库数据库（`app.db`、`appinfo.db`） |
| `src/crypto.c` | SHA-256、AES-128-CBC、CRC32C、RSA-2048 |
| `src/web.c`、`web/index.html`、`web/legacy.html` | 网页面板及旧版浏览器兼容页面 |
| `test/` | 单元测试（`bash test/run.sh`） |
| `tools/pdb_*_template.bin` | PlayGo 记录布局（不含游戏数据） |
| `third_party/sqlite/` | SQLite amalgamation |

## 致谢

PS4Mount 除下列注明内容外，未复制其他项目的代码。本中文分支保留上游全部版权和许可证声明。

| 项目 | 作者 | 许可证 | 用途 |
| --- | --- | --- | --- |
| [PS4Mount](https://github.com/gasb07/ps4mount) | gasb07 及上游贡献者 | GPL-3.0-or-later | 原始项目与全部核心功能 |
| [PS5 Payload SDK](https://github.com/ps5-payload-dev/sdk) | John Törnblom | GPL-3.0-or-later | 工具链、头文件和链接到 payload 的运行时 |
| [LibOrbisPkg](https://github.com/maxton/LibOrbisPkg) | maxton | LGPL-3.0 | fake PKG 密钥（`PkgDerivedKey3Keyset`，位于 `src/keys.h`），以及 PKG 条目加密、条目 ID 和 `playgo-chunk.dat` 布局参考 |
| [SQLite](https://sqlite.org) | SQLite 作者 | 公有领域 | `third_party/sqlite/`（amalgamation 3.46.1），用于写入游戏库数据库 |
| [ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus) | drakmor | GPL-3.0 | USB 游戏自动挂载和固件 12.00+ 使用 `sceAppInstUtilAppInstallAll` 注册游戏的灵感来源，未使用其代码 |
| [ps5-app-dumper](https://github.com/EchoStretch/ps5-app-dumper) | EchoStretch | 见原项目 | 媒体标签页快捷方式参考（`applicationCategoryType` 65536 与 `deeplinkUri`），未使用其代码 |

## 许可证

PS4Mount 及本中文分支采用 GNU General Public License v3.0 或更高版本，详见 [LICENSE](LICENSE)。
项目链接 PS5 Payload SDK 运行时（GPL-3.0-or-later）；`src/keys.h` 包含 LibOrbisPkg 以 LGPL-3.0 发布的数据；SQLite 属于公有领域。

本项目与 Sony Interactive Entertainment 无任何隶属关系，也未获得其认可。请仅用于您合法拥有的游戏。
