# Changelog

## 0.3.6 — 2026-12-25

### 变更
- `engines.dsh` 上界放宽为 `<0.5.0-0`（`>=0.2.0-rc.2 <0.5.0-0`），纳入 DSH 0.4 系列；按 0.4.0-alpha.1 升级指南与源码核对，本版无代码改动。

## 0.3.5 — 2026-12-24

### 变更
- 插件管理页显示元数据：新增 `locale/zh.json` / `locale/en.json` 的 `meta.title`、`meta.description` 与 `icon.svg`（36×36），package.json 导出 `./locale/*.json` / `./icon` 并加入 `files`。此前插件页只显示包名，无图标与描述。标题：中文「系统 HUD」/ English「System HUD」。

## 0.3.4 — 2026-12-22

### 修复

- **口径字段在快照组装时被丢掉**：`lib/sample.js` 的 `tickSlow` 用固定字段重建 memory/disk、`getSnapshot` 用固定字段重建 host，导致 0.2.0 起新增的 `memory.scope / cgroupVersion / hostTotalBytes / limitBytes`、`disk.scope / mount / source`、`host.hostCores / scope` 从未进入快照。面板上的内存「容器」徽标与「宿主 X」对照、磁盘「宿主分区 · 设备 → 挂载点」说明、CPU「宿主 128 核」等在云手机上实际都不会显示。
  - 改为展开透传（`...mem`、`...disk`），host 补 `hostCores / scope / uptimeScope`；darwin 内存补 `scope: 'host'`。
  - 新增冒烟回归：启动真实 sampler，断言 `memory.scope`、`disk.scope`、`disk.mount`、`host.scope`、`host.hostCores` 出现在快照里（46/46）。
- 实机验证（隔离实例，DSH 0.3.0-rc.4 / macOS）：快照返回 `host.hostCores=10, host.scope=host`、`memory.scope=host, hostTotalBytes=34359738368`、`disk.scope=mount, disk.mount=/System/Volumes/Data, disk.source=/dev/disk3s5`。

## 0.3.3 — 2026-12-20

### 修复
- 速率显示：`0B B/s` 这类重复单位改为 `0B/s`（`rateText` 不再追加 `B/s`）。
- 底栏 / 底条 / 右栏面板的「读」「写」标签与数值之间补空格，不再出现「读0B 写153K」。
- 右栏磁盘 IO 行不再把数值推到列尾（去掉 `margin-left:auto`，标签与数值 6px 相邻），两列不再出现大段空白。
- 温度不可用时不再渲染「温度 —」（Windows 等无免特权温度来源的平台）。

### 变更
- `fastMs` 三处默认值对齐 3000：宿主 `DEFAULTS`、bundle `cordis.patch.yml`、客户端 `DEFAULT_CONFIG`。

## 0.3.2 — 2026-12-20

### 修复
- Windows 下磁盘读写速率恒为 `null`（面板显示「读 — 写 —」）：补上 `Win32_PerfRawData_PerfDisk_PhysicalDisk` 累计计数器采样（PowerShell + CIM，绝对路径、`-NoProfile`），复用与 Linux `/proc/diskstats` 相同的差分逻辑；采样失败只降级为空值 + `disk-io` 警告，不抛错、不阻塞事件循环。
- 新增 `parseWindowsDiskIo` 冒烟用例（单对象 / 数组 / 空 / 脏数据 / 负值）。

### 变更
- `fastMs` 默认 1000ms → 3000ms（此前单页面约 1 次/秒的 `snapshot` 请求）；设置里仍可切 1s / 2s / 5s。

## 0.3.1 — 2026-12-19

### 修复
- **DSH 0.3 兼容**：自挂 HTTP 路由改为 `register({ auth: 'required' })` 声明式鉴权。0.3 起 `connection.admit()` 会访问 `connection.authentication` 子服务，未注入该服务的 fiber 调用会抛 `cannot get property "connection.authentication" without inject`，导致前缀路由全部 400（前端表现为「加载失败」/空数据）。
- handler 内的 `admit()` 保留为 0.2.x 兜底：仅在命中该注入错误时回落到声明式鉴权；admit 的其它异常仍按原路径冒泡（由 webserver 统一返回 400），行为不变。
- `engines.dsh` 放宽为 `>=0.2.0-rc.2 <0.4.0-0`（在 0.3.0-rc.4 上实测路由 200/401 正常）。

## 0.3.0 — 2026-12-19

### 新增：Windows 宿主支持

之前 `PLATFORM` 只认 darwin / linux，Windows 落到 `other`：CPU 有值（`os.cpus()` 差分跨平台），但内存、磁盘、网络、IO 全部为 `null`，面板显示 `—`。

- 新增 `windows` 平台，宿主在 Windows 上时：
  - **内存**：`os.totalmem()` / `os.freemem()`（无 cache 细分的免特权口径，`cacheBytes` 为 null）；
  - **磁盘**：`fs.statfs`（libuv 走 `GetDiskFreeSpace`，零子进程）；采样盘符优先 `DSH_HOME` 所在盘，回退用户目录盘、系统盘；`scope="volume"`；
  - **网络**：`netstat -e` 累计收发字节（英文/中文系统输出都能解析），`iface` 为 null（该系统只给所有接口合计）；
  - **CPU / 每核**：沿用 `os.cpus()` 差分；`load` 在 Windows 置 null（`os.loadavg()` 恒为 0，不显示假数据）；
  - **温度**：`unsupported`（Win32 需管理员 + WMI，不做免特权猜测）；**Top 进程**：不给（`Get-Process` 只有累计 CPU 时间，无法换算百分比）。
- 面板：平台标签显示 `Windows`，磁盘显示盘符徽标（如 `C:`）。
- `diagnostics` 增加 `windows` 段（盘符、`statfs`、`netstat -e` 原始输出），便于远程确认真实数据。
- 冒烟新增 3 条（`netstat -e` 中英文输出、退化解析、盘符推导）：44/44。

> Windows 分支的解析逻辑有离线夹具覆盖，但尚未在真实 Windows 上跑过宿主；如显示异常可用设置页「诊断」复制数据反馈。

## 0.2.2 — 2026-10-26

### 调整（设置页头部）

- 去掉「恢复默认」按钮：配置项较多时误触会一次清空位置/指标/采样/阈值，保留 GitHub / 问题反馈 / 检查更新 / 诊断 四个动作。
- 头部标题与动作改为单行不换行，按钮改为紧凑尺寸（26px 高、11px 字号），窗口变宽时不再掉到第二行。

## 0.2.1 — 2026-10-26

### 修复 / 澄清

- CPU 行「容器 容器 4 核」重复：`containerCores` 文案改为 `{n} 核`，与「容器」前缀组合为「容器 4 核 · 宿主 128 核」。
- 磁盘在 Linux 上始终显示「宿主分区」徽标，并在容量条下方给出 `宿主分区 · 设备 → 挂载点`（如 `overlay → /`）；设置页补充说明：容器空间配额无法在容器内读取，容量来自 overlay 底层宿主分区。
- 云手机更新后需**重启 dsh 宿主**，host 半区新增的 `disk.scope/mount/source` 与温度/内存口径字段才会生效。

## 0.2.0 — 2026-10-26

### 云手机口径确认与标注完善

根据云手机诊断数据（cgroup v1，`cpu.cfs_quota=400000/100000`、`memory.limit_in_bytes=8590983168`、宿主 128 核 / 502 GiB）确认并改进：

- **核数**：容器显示 4 核（cgroup 配额），同时标注「宿主 128 核」作为对照；宿主原始核数新增 `host.hostCores`。
- **内存**：容器口径显示 ~1.01 GiB / 8.0 GiB、缓存 83 MB（容器 `memory.stat`），宿主总量 502 GiB 作为对照；0.1.7 修复后不再出现 `0B` / `63.3G`（后者来自宿主 `Cached`）。
- **温度**：云手机只有虚拟 ACPI zone（`acpitz`，51.3/54.6°C），标注改为「宿主 ACPI」，不再误称「宿主 SoC」。
- **磁盘**：根文件系统是 overlay（`upperdir` 在宿主 containerd 快照目录），`df /` 显示的是底层宿主分区容量（416G），确实不是容器配额；0.1.8 起标「宿主分区」。
- **网络**：容器 netns（`eth0` + `tun0`），不是整机全部网卡；运行时长是宿主内核 uptime。
- 新增云手机 cgroup v1 回归测试（真实数值），冒烟 41/41。

## 0.1.8 — 2026-10-26

### 说明 / 改进（云手机磁盘口径）

- 澄清磁盘口径：Linux 容器里只跑了 `df -k /`，拿到的是**容器根挂载所在的宿主分区**（云手机上就是 `/data` 分区），既不是整机所有磁盘，也不是容器配额。
- 快照新增 `disk.mount` / `disk.source` / `disk.scope="mount"`；Linux 上面板显示「宿主分区」徽标，hover 可看 `设备 → 挂载点`。
- `diagnostics` 增加 `dfRoot` 原始输出，便于确认云手机的挂载与容量。
- 契约与冒烟测试同步（40 → 41 条）。

## 0.1.7 — 2026-10-26

### 修复（云手机 / Linux 容器）

- CPU 在 Linux 容器里永远显示 `—`：`sampleFast` 的 cgroup 累计用量 `_cgUsage/_cgAt` 没有回传，下一轮拿不到基线；已修复并补测试。
- 内存口径错误（`0B / 8.0G`、`缓存 63.3G`）：容器内混用了「宿主 MemTotal/MemAvailable」与「cgroup 上限」。改为容器口径 `memory.current` / `memory.max` / `memory.stat.file`，宿主总量单独保留（`hostTotalBytes`），无 cgroup 时回退宿主口径。
- 慢设备/云手机上 fast 层偶发被拖慢导致误报「已过期」：stale 阈值改为 `max(4×周期, 8s)`。
- 新增 `POST /system-hud/diagnostics`：返回 `/proc/self/cgroup`、cgroup v1/v2 原始值、meminfo、thermal zones、网卡名，便于在云手机上确认真实数据源（只读、无凭据）。
- 契约新增字段：`cpu.scope/cgroupCores`、`memory.scope/cgroupVersion/hostTotalBytes/limitBytes`、`temperature.scope/zones`、`host.scope/uptimeScope`；
- UI：容器口径的内存/CPU 标注「容器」，温度标注「宿主 SoC」，内存图例显示「宿主 X」（与容器上限对照）。

> 0.1.4–0.1.6（隐私门禁、每核动态网格、cgroup 核数/上限）由并行会话发布；本版在其之上补齐 CPU 差分回传、容器内存口径与诊断通道。

## 0.1.6 — 2026-10-26

### 修复（容器/云手机环境读到宿主机规格）

在 4 核 / 8G 的容器里，面板会显示「128 核 · 内存 137G / 502G」——因为 `os.cpus()` 与 `/proc/meminfo` 看到的是**宿主机**，没有读 cgroup 配额。

- **核数**：新增 `readCgroupCores()`（v2 `cpu.max` / v1 `cpu.cfs_quota_us`+`cfs_period_us` / `cpuset.cpus.effective`），与 `os.cpus()` 取 min
- **内存**：新增 `readCgroupMemBytes()`（v2 `memory.max` / v1 `memory.limit_in_bytes`，`max` 视为不限），total 取 min(宿主机, cgroup)，used = total - available
- **CPU 使用率**：容器限核时改用 `cpu.stat` 的 `usage_usec` 增量 ÷（耗时 × 配额核数），不再用宿主机 128 核口径；此场景隐藏"每核占用"网格（宿主机核与容器配额无映射关系）
- 新增纯函数 `parseCpuMax` / `countCpuList` 及 6 条冒烟断言（39/39 通过）

## 0.1.5 — 2026-10-26

### 修复（多核机器上右侧面板布局重叠）

- **每核占用网格固定高度导致溢出**：`.huds-coregrid` 原来 `grid-template-columns:repeat(10,1fr)` + `height:30px`，128 核时需要 13 行，内容溢出并压住后面的「磁盘 / 温度」卡片（在 128 核 Linux 机器上复现）
- 改为**按核数动态列数**（≤24 核 10 列 / ≤48 核 14 列 / >48 核 20 列），容器 `height:auto` + `max-height:66px` + `overflow:hidden`，行高统一 `grid-auto-rows:6px`，柱高按行高换算
- 128 核离线合成渲染验证：柱状在 20 列内排完，后续卡片不再被覆盖

## 0.1.4 — 2026-10-26

### 隐私

- 文档与离线 harness 的示例机型统一改为 `Example Mac` / `Apple M2 Pro` / `macOS 15.0`：移除真实机型与真实会话标题；`scripts/smoke.mjs` fixture 同步脱敏（品牌串、网卡地址）。
- 删除含真实运行数据的截图：`docs/screenshots/03-live-hero.png` … `07-live-settings-nav.png` 与 `docs/mockups/**` 效果图；只保留由 `scripts/render-test.mjs` 用假数据重新生成的 `01-regions.png` / `02-settings.png`，并新增 `docs/screenshots/MANIFEST.md` 登记来源。
- 新增门禁 `scripts/check-privacy.mjs`（本机绝对路径 / 私有主机名 / 凭据）与 `scripts/check-shots.mjs`（截图必须由离线 harness 生成并在 MANIFEST 登记），接入 `npm run check`、CI 与 release。

### 修复

- `.github/workflows/release.yml`：`node scripts/verify-plugin.mjs` 原先因缩进被 YAML 折叠进上一步 `name`，从未执行；现移入 `run:` 块，发布时恢复插件标识一致性校验。

### 打包

- `files` 由 `"docs"` 改为 `"docs/*.md"`：只发布文档，不再把截图 / 效果图打进 npm 包。

## 0.1.3 — 2026-10-26

### 修复

- 右侧面板内存/磁盘的「值 / 总量」缺少空格（`22.1G/ 32.0G` → `22.1G / 32.0G`）。

## 0.1.2 — 2026-10-26

### 改进（右侧「系统」面板重设计）

- 面板改成响应式：右栏默认（420px）单列，≥600px 双列（左 CPU/磁盘/温度，右 内存/网络/更多），进程表通栏；不再被拉宽成单列稀疏布局。
- CPU：主值收进 64px 环形（不再重复大数字），右侧接 60s 趋势 + 峰值；每核改成 10 列小网格，带 0–100% 基准与最高/最低。
- 内存：分段条（已用/缓存）+ 图例（可用/交换）。
- 磁盘：剩余百分比徽标 + 读写速率；网络：上行/下行各一行 + 独立 sparkline + 累计流量。
- 温度不可用改为显式虚线说明条（不再整块消失）；首帧/过期仍按策略显示 `—`。
- Top 进程：表头 + 按 CPU/按内存排序 + 行内占比条。
- 底部新增 功耗/运行时长/核数 chips。
- 修复：stale 判定按 section 采样周期（fast/slow/top），内存/磁盘不再误报「已过期」。
- 默认隐藏指标从 `["load","processes"]` 改为 `["load"]`（Top 进程默认可见）。
- 设计规范见 `docs/PANEL-DESIGN.md`，效果图 `docs/mockups/panel-redesign/`。

## 0.1.1 — 2026-10-25

### 修复

- 右侧「系统」tab 打开后显示「这类内容还没有可用的查看方式」：`sidebar.right.pane.tab` 的 body 注册 `key` 必须等于 `sidebarRightTabs.register` 的 `id`（DSH 用 `entryKey = definition.id` 查找 body），之前写成了 `system-hud`。
- `scripts/verify-plugin.mjs` 增加一条回归校验：tab type id 与 body key 必须一致，防止再次发布坏包。

## 0.1.0 — 2026-10-25

首个可用版本（M1）。

### 与其他插件规范对齐（2026-10-25）

- 脚本命名统一为 `test-ui`，新增 `release-notes`
- 发布工作流改为 OIDC Trusted Publishing（去掉 `NPM_TOKEN`）+ CHANGELOG 抽正文 + GitHub Release
- CI 直接对齐 `dsh-phone`
- 设置页 switch 改用 DSH primitives `P.Switch`；设置页图标用 `IconGaugeOutlineRegular`
- README 补齐「功能特性 / 已知限制 / 检查更新 / 安全 / 结构」章节；新增 `docs/CONSISTENCY.md` 对照表

### 设置页

- 顶部按其他插件规范补齐：标题图标 + 版本号、GitHub、问题反馈、检查更新、恢复默认；
- Host 新增 `update-check`（npm registry，10 分钟缓存，404 视为「尚未发布」）；
- 设置页控件统一走 DSH primitives（Button / Switch / SegmentedTabs / Modal），只用 `--dsw-*` token。

### 新增

- Host 半区：`/system-hud` 前缀路由（`snapshot` / `config` / `save-config` / `refresh`），`connection.admit` 认证围栏，配置持久化到 `$DSH_HOME/system-hud/config.json`（0600，原子写）。
- 分层采样：快层（CPU + 网络，默认 1s）、慢层（内存 / 磁盘 / 磁盘 IO / 温度，默认 5s）、Top 进程（默认 30s）；累计量差分、单飞、失败保留旧值、无订阅者暂停。
- 平台支持：macOS（`vm_stat` / `netstat -ibn` / `df -k` / `ioreg` / `sysctl` / `ps`）与 Linux（`/proc/stat`、`/proc/meminfo`、`/proc/net/dev`、`/sys/class/thermal`）。
- Client 半区：三个原生位置（`conversation.session.header.utilities`、`conversation.composer.dock`、`sidebar.footer.action`）、右侧「系统」tab（`sidebar.right.pane.tab`）、设置页（`settings.section`）。
- 设置项：三个位置 + 备选底栏开关、指标开关与顺序、不可用数据策略（隐藏 / 显示 — / 代理）、采样周期、阈值与颜色、点击行为、悬停延时。
- 状态处理：`sampledAt` 计算 stale；温度不可用在 macOS 上按策略渲染，不填 0。
- 真实宿主验证：在隔离 `DSH_HOME` 启动 `dsh web`，`/system-hud/snapshot` 返回真实指标（未认证 401），浏览器加载客户端 bundle 后侧栏卡片正常渲染。
- 工程：`npm run check`（语法 + i18n 键一致）、`npm run smoke`（离线解析/差分/配置）、`npm run render`（离线 UI 预览 + 截图）、CI 与 tag 发布工作流。
