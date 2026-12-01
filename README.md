# DVD-VR Splitter 2

按 DVD-VR 光盘 **IFO 里的节目表**，把 `VR_MOVIE.VRO` 无损拆成一个个 `.mpg`。
是 [spinningbanana/dvd-rtr-vmg0-splitter](https://github.com/spinningbanana/dvd-rtr-vmg0-splitter) 的重写版。

- 版本：**2.4.1**
- 语言：**中文 / 日本語 / English**（界面右上角切换，选择会记住）
- 许可：GPL-3.0（沿用原项目）
- 依赖：Python 3.9+；GUI 需 PySide6；`--remux` 需 ffmpeg
- 实测盘片：**日立 Hitachi DZ-GX20**（DVD-RAM，VR 模式）—— 2 个节目、66.6 MB、92.59 秒

---

## 一、原版错在哪

| 偏移 | 原版认为 | 实际含义 |
|---|---|---|
| `0x100` | “片段表起点” | `pgit_sa` —— **节目表**（Program Information Table） |
| `0x104` | “片段表终点” | 同一区域的结束指针 |
| `0x130` | “标题表” | `def_psi_sa` —— 默认节目集信息（标题文字） |

它再用 `0x6540 / 0x32A0` 两字节“标记”在节目表里逐条扫描猜片段。
在日立 DZ-GX20 的盘上，扫出来的是播放列表里的地址和日期，于是：

```
一张 2 个节目的盘 → 被当成 31 个片段
输出 30 个文件：27 个 0 字节、1 个 1 帧、1 个 11 帧、1 个整片
ffmpeg 还在第 20 段报错：Invalid duration for option t: 1.111e-05
```

## 二、正确结构（本程序的解析依据）

```
0x000  "DVD_RTR_VMG0"
0x100  pgit_sa  → pgiti{ zero(2), nr_of_pgi(1), nr_of_vob_formats(1), pgit_ea(4) }
                  vob_format_t × nr_of_vob_formats（每个 60 字节）
                  pgi_gi{ nr_of_programs(2) }
                  vvobi_sa[program]（4 字节，相对 pgit_sa）
0x130  def_psi_sa → 标题文字

vvob_t（21 字节）: attr(2) 录制时间(5) data1(1) format_id(1) s_ptm(4+2) e_ptm(4+2)
  其后: (attr & 0x80 ? adj_vob(12) : 0) + 2
        vobu_map{ n_time(2), n_vobu(2), time_off(2), vob_off(4，单位扇区) }
        time_info × n_time（7 字节）
        vobu_info × n_vobu（3 字节，后 14 位是扇区数）
```

每个节目在 VRO 里是**连续字节区间**：

```
起点 = vob_off × 2048
长度 = Σ(vobu_size) × 2048
```

直接拷贝 —— 不重编码、不需要 ffmpeg、切点精确到 VOBU。

## 三、实测（Hitachi DZ-GX20 盘镜像）

| 节目 | 录制时间 | 时长 | 大小 | VRO 偏移 | 导出后帧数 |
|---|---|---|---|---|---|
| #1 | 2026-11-11 17:36:20 | 00:01:02.562 | 45.0 MB | 0 | 1875 ✓ |
| #2 | 2026-11-11 17:50:32 | 00:00:30.030 | 21.6 MB | 47,228,928 | 900 ✓ |

- 合计 66.6 MB / 92.59 秒 = 2775 帧，与整盘解码一致
- 导出字节数完全吻合，节目 2 的起点正好等于节目 1 的终点
- ffprobe 校验：mpeg2video + ac3，704×480，29.97 fps

## 四、用法

### 图形界面

双击桌面「DVD-VR 分割器」→ 右上角选语言 → 选 `DVD_RTAV` 目录 → 读取光盘信息
→ 勾选节目 → 开始导出。

输出文件按 **IFO 里的录制日期时间**命名：`2026-11-11_17-36-20.mpg`；
没有录制时间时退回 `program_01.mpg`；同名自动加 `_2`。

### 界面（2.4.0：紧凑布局 + 二级界面）

顶部两个页签：**导出** / **节目列表**，各管一件事，主界面不再拥挤。

- **导出页**：目录 / IFO / VRO 三行（不再挤在一行），输出目录、输出格式、去横纹、跳过读错、开始/取消、进度、日志
- **节目列表页**（二级界面）：全选 / 全不选、**按日期筛选**、**排序**（时间/大小/节目号）、右上角实时显示「共 N 个，已选 M 个」
- 读取光盘后自动跳到节目列表页；勾选状态跨筛选保留，切换日期不会丢选择

<img src="screenshots/v2.4.0/list-zh.png" width="720">
### 界面（2.3.0：Fluent 深色界面）

基于 [PySide6-Fluent-Widgets](https://github.com/zhiyiYo/PySide6-Fluent-Widgets)（8k+ star）重做了界面：深色卡片、圆角控件、主色按钮，图标也重新设计（切割的光盘 + 播放三角）。

<img src="screenshots/v2.3.0/ui-zh.png" width="720">

<img src="screenshots/v2.3.0/icon.png" width="96">
### 输出格式（2.2.0 新增 MP4）

界面上「节目列表」右下角有 **输出格式** 下拉框，命令行用 `--format`：

| 格式 | 说明 | 用途 |
|---|---|---|
| `mpg` | **无损直拷**，最快（68 MB 约 0.1 秒） | 存档、后期剪辑 |
| `remux` | 用 ffmpeg 重封装成规整 MPG（不重编码） | 某些播放器/软件不认原始 VOB 时间戳时 |
| `mp4` | **H.264 + AAC**，质量优先；去横纹可选（界面「MP4 去横纹」复选框 / `--deint`） | 手机/电视/微信直接播放 |

MP4 的默认参数（质量优先）：

- 视频：`libx264 -crf 16 -preset slow -pix_fmt yuv420p -profile high`
- 去横纹：检测到隔行（本机素材是 `tt`，顶场优先）自动用 **`bwdif=mode=send_frame:parity=tff`**；
  可用 `--deint frame|field|off` 控制（`field` 输出 59.94p 更顺滑，`off` 不处理）
- 音频：AC-3 → AAC 192 kbps 立体声
- 容器：MP4 + `+faststart`（网页/手机秒开），并标记 BT.601 色彩
- 中间文件写在系统临时目录，转码完成/失败都会删除，输出目录里只会留下 `.mp4`

```bat
:: 无损 MPG（默认）
python dvdvr_split.py --ifo ... --vro ... -o D:\out

:: 直接转 MP4（画质优先，自动去横纹）
python dvdvr_split.py --ifo ... --vro ... -o D:\out --format mp4

:: 更高画质 / 更慢编码，或 59.94p 双倍帧率
python dvdvr_split.py --ifo ... --vro ... -o D:\out --format mp4 --crf 12 --preset veryslow
python dvdvr_split.py --ifo ... --vro ... -o D:\out --format mp4 --deint field
```

### 命令行

```bat
:: 列出节目（可加 --lang zh|ja|en）
python dvdvr_split.py --ifo G:\DVD_RTAV\VR_MANGR.IFO --vro G:\DVD_RTAV\VR_MOVIE.VRO --list

:: 导出全部 / 指定节目 / 重封装
python dvdvr_split.py --ifo ... --vro ... -o D:\out
python dvdvr_split.py --ifo ... --vro ... -o D:\out --programs 2 --remux --lang ja
```

退出码：0 成功，2 解析/导出错误（原因打印到 stderr），130 取消。

## 五、2.1.0 相对 2.0.0

| 项目 | 2.0.0 | 2.1.0 |
|---|---|---|
| 界面语言 | 仅中文 | **中文 / 日本語 / English**，可切换并记住（`%APPDATA%\DVDVRSplitter\config.json`） |
| 命令行语言 | — | `--lang zh\|ja\|en`，也可用环境变量 `DVDVR_LANG` |
| 文件名 | `01_2026-11-11_17-36-20.mpg` | **`2026-11-11_17-36-20.mpg`**（直接用 IFO 的录制日期时间） |
| 重名处理 | 无 | 自动追加 `_2`、`_3` |
| 系统语言识别 | 无 | Windows 用 `GetUserDefaultUILanguage`，其它平台看 `LANG` |

### 2.1.1 修复（2026-11-12）

- **输出目录不可写时给出可读提示**：以前在光盘 / 虚拟光驱上点“开始导出”会弹一大段
  `Traceback … OSError: [WinError 685]`；现在会提示“输出目录不可写，请换成本地硬盘目录”。
- 默认输出目录改用**真实写入测试**判断（`os.access()` 在虚拟光驱/光盘上会误判为可写）。
- 命令行模式同样校验输出目录，错误信息三种语言都有。

### 2.1.2 修复（2026-11-12）

- **读盘出错时不再弹 traceback**：改为可读提示，并明确列出常见原因
  —— **摄像机/录像机断电或电池耗尽（USB 连接会立刻中断）**、**USB 数据线松动/被拔出**、
  光盘划痕/脏污、虚拟光驱掉线、镜像不完整。
  （实测触发场景：日立 DZ-GX20 电池耗尽，正在从机身 USB 读盘，报 `OSError: [Errno 22]`）
- 读取改为 **64 KB 分块 + 3 次重试**（每次重试前重新 seek），瞬时断连更容易挺过去；
  仍失败时报出**具体偏移**和**已写入字节数**。
- 新增 **「读取错误时跳过」** 选项（命令行 `--skip-errors`）：光盘有划痕时可跳过坏块继续导出，
  跳过的位置会写进日志。

### 2.4.1 修复（2026-12-01）

- **切换语言没反应**：Fluent 的 `ComboBox` 不是 `QComboBox`，`addItem(text, data)` 会丢掉 userData，
  于是 `currentData()` 恒为 `None`，语言处理函数直接 return。
  改为「索引 → 语言代码」映射；顺带修好启动时下拉框不显示当前语言的问题（以前总是显示“中文”）。
- 日期筛选/排序同理，已在本版前一次提交改为索引映射。
### 2.4.0 新增（2026-12-01）

- 界面改为**紧凑布局**：卡片内边距缩小、控件分行排列，窗口最小尺寸 880×540
- 新增**二级界面「节目列表」**：与「导出」页签切换，列表独占整页
- 节目列表支持**按日期筛选**（下拉列出盘上所有录制日期及数量）和**排序**（时间↑↓、大小↑↓、节目号）
- 勾选状态与筛选解耦：切换日期/排序不会丢失已选节目；右上角实时统计
### 2.3.0 新增（2026-12-01）

- **界面换成 PySide6-Fluent-Widgets**（深色 Fluent 风格，卡片式布局）
- **去横纹改为可选项**：界面「MP4 去横纹（反交错）」复选框，命令行 `--deint auto|off`
- **子进程不再弹控制台窗口**：ffmpeg / ffprobe 全部以 `CREATE_NO_WINDOW` 运行
- **重新设计程序图标**：渐变底 + 切开的光盘 + 播放三角，任务栏/标题栏/exe 图标统一
  （并设置 AppUserModelID，任务栏显示自己的图标而不是 Python 图标）
### 2.2.0 新增（2026-11-23）

- **MP4 输出**（H.264 + AAC），质量优先：CRF 16 / preset slow；
- **自动去横纹**：检测源是否隔行（`field_order`），隔行时用 `bwdif` 反交错，
  实测同一帧对比：原始 MPG 有明显的横向拉丝，MP4 干净无横纹；
- 中间文件放系统临时目录，成功/失败都自动清理，输出目录只留最终文件；
- 命令行新增 `--format mpg|remux|mp4`、`--crf`、`--preset`、`--deint`。

### 2.1.5 修复（2026-11-14）

- **不再对“IFO 与 VRO 长度对不上”一刀切报错**。DVD-RAM 反复用同一张盘录制后，IFO 里会残留以前录制的节目条目
  （删除只是打标记，空间被后来的录制重用，新录制从偏移 0 开始），VRO 里只剩最后一组的实际数据。
- 程序现在会按“字节区间是否连续”把节目**分组**，自动选出能与当前 VRO 对上的那一组，
  其余条目标记为“数据不在 VRO 里”并取消勾选；同时弹窗说明原因。
- 若最后一组也超出 VRO 末尾，会提示“拷贝可能不完整”，导出时在末尾截断。
- 命令行默认只导可用节目，`--force` 可强制导出全部（会出现花屏/错位）。
### 2.1.4 改进（2026-11-12）

- 新增 **「关于」** 按钮（右上角，命令行 `--about`）：弹窗里显示
  **上游项目**（spinningbanana / dvd-rtr-vmg0-splitter）与**本版本仓库**（NingbingHG / dvdvr-splitter），
  各配 GitHub 头像（圆形裁剪）和可点击链接，底部标注 GPL-3.0 与实测设备 DZ-GX20。

### 2.1.3 改进（2026-11-12）

- **默认输出目录改为 Windows 的「视频」文件夹**（用 SHGetKnownFolderPath(FOLDERID_Videos) 获取，
  尊重 OneDrive 重定向；本机为 `D:\Videos`）。
- **输入与输出在同一个光驱时弹出提醒**：
  - 导出前检测到同盘 → 弹「输出目录和输入文件在同一个盘（X:），光驱通常是只读的，确定继续吗？」，
    默认按钮为「否」；
  - 手动点「浏览…」选到光驱上的目录时，立刻提示换成本地硬盘目录。

## 六、已知限制

- 只支持 VR 模式 `DVD_RTR_VMG0`；DVD-Video 的 `VIDEO_TS` 不支持（会明确报错）
- CPRM 加密盘只能警告，无法解密
- 一个节目导出一个文件；节目内部若还分 cell，需要按 PSI 再细分（未实现）
- 输出是原始 VOB 字节流，VLC / PotPlayer 可直接播放；剪辑前建议 `--remux` 或
  `ffmpeg -i in.mpg -c copy out.mp4`

## 七、提交到上游

给原作者仓库的 fork + PR 材料在 `E:\DVD\upstream\`：

```
contrib\dvdvr_split.py     要新增的文件
contrib\README_v2.md       说明
contrib\commit-message.txt 提交信息（英文，含 DZ-GX20 实测数据）
contrib\PR.md              PR 标题与正文（英文 + 日文摘要）
contrib\publish.ps1        一键 fork + 提交 + 开 PR（需 GITHUB_TOKEN）
contrib\发布步骤.md         手动步骤 / 补丁用法
patch\0001-*.patch         git format-patch 补丁（已验证 git am 可用）
dvdvr-splitter-v2.bundle   git bundle
```

## 九、界面截图（中 / 日 / 英）

完整截图在仓库 `screenshots/v2.1.4/` 下，每个功能三语各一张。

| 功能 | 中文 | 日本語 | English |
|---|---|---|---|
| 主界面 / 节目列表 | <img src="screenshots/v2.1.4/zh/01-main.png" width="340"> | <img src="screenshots/v2.1.4/ja/01-main.png" width="340"> | <img src="screenshots/v2.1.4/en/01-main.png" width="340"> |
| 关于（仓库 + 头像） | <img src="screenshots/v2.1.4/zh/02-about.png" width="340"> | <img src="screenshots/v2.1.4/ja/02-about.png" width="340"> | <img src="screenshots/v2.1.4/en/02-about.png" width="340"> |
| 输入/输出同盘提醒 | <img src="screenshots/v2.1.4/zh/03-same-drive.png" width="340"> | <img src="screenshots/v2.1.4/ja/03-same-drive.png" width="340"> | <img src="screenshots/v2.1.4/en/03-same-drive.png" width="340"> |
| 导出完成 | <img src="screenshots/v2.1.4/zh/04-export-done.png" width="340"> | <img src="screenshots/v2.1.4/ja/04-export-done.png" width="340"> | <img src="screenshots/v2.1.4/en/04-export-done.png" width="340"> |
| 输出目录不可写 | <img src="screenshots/v2.1.4/zh/05-output-unwritable.png" width="340"> | <img src="screenshots/v2.1.4/ja/05-output-unwritable.png" width="340"> | <img src="screenshots/v2.1.4/en/05-output-unwritable.png" width="340"> |

---

## 附录：v2.1.5 如何判断 IFO 与 VRO 是否匹配

v2.1.5 的容错**完全建立在 IFO（`VR_MANGR.IFO`）的解析结果上**，不猜、不扫关键帧，只按 IFO 记录的地址去算字节区间。

### 1. IFO 里存了什么

```
0x100  pgit_sa ─────────────► PGI 表（节目表）
                              ├─ +0..3   : nr_of_pgi / nr_of_vob_formats
                              ├─ +8      : vob_format_t × N（每个 60 字节）
                              ├─ 之后 2B : nr_of_programs   ← 节目数
                              └─ 之后 4B×N: vvobi_sa[]      ← 每个节目的相对偏移
                                                 │
每个节目 = 1 条 VVOB 记录 ◄──────────────────────┘
   vob_attr(2) | 录制时间(5) | format_id(1) | s_ptm(4) | e_ptm(4)
   + n_time(2) | n_vobu(2) | vob_off(4) | VOBU 大小表（每项 2B，低 14 位）
```

一个节目的字节区间：

```
起点 = vob_off × 2048
长度 = Σ (vobu_size & 0x3FF) × 2048
终点 = 起点 + 长度
```

### 2. 为什么会出现“同一个偏移 0 的多组节目”

DVD-RAM 可重写：相机里「删除节目」只是**打删除标记**，IFO 的节目条目仍然保留；空间被后续录制重新分配，**新录制从偏移 0 开始写**。于是 IFO 里同时存在旧条目和新条目，而 VRO 里只剩最后一次录制的数据。

### 3. 判断算法（4 步）

```
① 解析 IFO → 得到每个节目的 [起点, 终点)
② 分组：下一个节目的起点 == 上一个节目的终点 → 同一组；
        不连续（尤其是回到 0）→ 开新组
③ 取最后一组，与 VRO 的真实文件大小比对：
     终点 == VRO 大小   → 这一组就是当前内容
     终点 >  VRO 大小   → 文件可能没拷全（导出时截断）
     起点 ≥  VRO 大小   → 这一组没有数据
④ 分类：
     usable  ：整段落在文件内   → 勾选导出
     partial ：跨过文件末尾     → 勾选，导出时截断
     missing ：不在这组/超出    → 取消勾选 + 告警说明
```

`--list` 会打印结论，GUI 会弹窗说明并自动改勾选。

### 4. 实测数据（日立 DZ-GX20，双面 DVD-RAM）

| 拷贝 | 节目数 | 分组（每组都从 0 开始） | VRO 实际大小 |
|---|---|---|---|
| A 面 | 29 | 组1 #1–#24（0 → 818,153,472）<br>组2 #25–#29（0 → 172,247,040） | 172,247,040 |
| B 面 | 9 | 组1 #1（0 → 48.7 MB）<br>组2 #2–#7（0 → 126 MB）<br>组3 #8–#9（0 → 95,201,280） | 95,201,280 |

### 5. 为什么信“最后一组”

三个独立证据互相印证：

| 证据 | A 面 | B 面 |
|---|---|---|
| 最后一组的字节终点 == VRO 大小 | 172,247,040 == 172,247,040 ✅ | 95,201,280 == 95,201,280 ✅ |
| 最后一组时长 == ffmpeg 实际解码时长 | 228.2 s == 228.16 s ✅ | 126.1 s == 126.05 s ✅ |
| 按旧组导出 | `ac-tex damaged`、`Invalid frame dimensions`（花屏） | 同左 |
| 按最后一组导出 | 2475 帧 / 82.58 s、1305 帧 / 43.54 s，零错误 ✅ | 同左 |

### 6. 行为与边界

- 默认**只导可用节目**，旧条目自动取消勾选并说明原因；
- 最后一组超出文件末尾时提示“拷贝可能不完整”，导出**在末尾截断**；
- `--force` 可强行导出 IFO 里全部条目（会花屏，仅用于诊断）；
- v2.1.5 是**纯读取**方案：不改盘上任何文件，也不重写 IFO 里的 VOB 表（M_AVFIT）。
  若相机仍显示旧节目或要求修复，请在相机上执行一次 **Update Control Info.**（或 Format Disc）。
