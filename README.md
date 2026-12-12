# MOBILE-DK2-MOD-ANYWHERE

让 **Door Kickers 2（安卓版，com.khg.doorkickers2）** 的 mod 目录从应用私有空间搬到
`/storage/emulated/0/Android/data/com.khg.doorkickers2/files/mods/`，
从而可以像普通文件一样用文件管理器、电脑、MTP、SAF 自由增删 mod。

**换目录本身不用改包**：放一个 `options.xml` 到外部目录即可，不用 root、不用 Xposed、不用动 APK。

**但游戏内的 mod 管理界面（勾选启用/停用的那个列表）必须改包才有**——
官方 APK 把入口按钮整段注释掉了，需要用
[AnthonyDNB/DK2-Mobile-Mod-Support](https://github.com/AnthonyDNB/DK2-Mobile-Mod-Support)
重打包。见[第四节](#四mod-管理界面需要改包)。

- 适用版本：DoorKickers2 1.14 (Android Google Play)，`gameVersion="114"`
- 结构依据：`lib/arm64-v8a/libdoorkickers2.so`（未 stripped）静态分析 + 真机实测

---

## 一、为什么需要它

安卓版 DK2 默认把可写数据根目录放在**应用私有目录**：

```
/data/user/0/com.khg.doorkickers2/files/
├── options.xml
├── mods/                  <-- mod 只能放这里
├── mods_upload/
├── roster.xml
├── campaign.xml
├── mapsaves.xml
├── unlocked.xml
├── data/
└── log.txt
```

这个路径有两个实际麻烦：

1. **普通文件管理器进不去**（需要 root，或者 `run-as`，或者 Shizuku）。
2. **`Android/data` 在 Android 11+ 对第三方应用被 SAF 屏蔽**，但游戏自己的私有目录更彻底——
   连 adb shell 的 `sdcard` 视角都没有。

于是装 mod 变成了：找 root 文件管理器 → 复制到 `Android/data/...` → 发现游戏读不到 →
再想办法用 root 搬进 `/data/data/...`。整个过程又慢又容易出错。

而这个游戏**本身自带一个官方开关**可以切换到外部目录，只是没有任何 UI 暴露它。

---

## 二、原理

### 2.1 引擎里没有硬编码 mod 路径

在 `libdoorkickers2.so` 里搜 `Android/data`、`getExternalFilesDir`、`getFilesDir`、`/files`，
**全部 0 命中**。mod 根目录完全是运行时算出来的。

启动引导函数 `0x600064` 对四个路径各调用一次 `Mods::LoadAllModsInFolder`：

```asm
0x6000d4  bl  LoadAllModsInFolder(g_mods, "mods_upload")          ; getcwd() 相对
0x6000e4  sprintf(buf, "%s/%s", getcwd(), "mods_upload")
0x600104  bl  LoadAllModsInFolder(g_mods, buf)                     ; 绝对
0x600114  bl  LoadAllModsInFolder(g_mods, "mods")                  ; getcwd() 相对
0x600134  sprintf(buf, "%s/%s", getcwd(), "mods")
0x600140  bl  LoadAllModsInFolder(g_mods, buf)                     ; 绝对
```

所以：

> **mods 根目录 = `getcwd()` + `"/mods"`**

### 2.2 `getcwd()` 由“可写游戏目录”派生

`OS_GetWritableGameFolder()` @ `0x5c4c00` 决定一切：

```asm
0x5c4c28  ldr   x0, [x23, #0x428]        ; 全局缓存
0x5c4c2c  cbnz  x0, 0x5c4cbc             ; 有缓存直接返回
0x5c4c34  ldr   x8, [x8, #0xb10]         ; g_app
0x5c4c40  ldr   x8, [x8, #0x10]
0x5c4c44  ldp   x19, x21, [x8, #0x20]    ; x19 = 内部路径, x21 = 外部路径
0x5c4c48  cbz   x21, 0x5c4c98            ; 外部路径为空 -> 用内部
0x5c4c5c  bl    #0x5c4ce8                ; sprintf("%s/options.xml", x21)
0x5c4c6c  mov   w1, wzr                  ; mode = F_OK
0x5c4c70  bl    #0xbff0b0                ; access(外部 options.xml, F_OK)
0x5c4c7c  cmp   w0, #0
0x5c4c80  csel  x19, x21, x19, eq        ; 存在 -> x19 = 外部路径
0x5c4c84  csel  x20, x8,  x20, eq        ; 标签 = "legacy external"
0x5c4cb0  str   x19, [x23, #0x428]       ; 写缓存
```

`x20` 初值指向 `"internal"`（`0x26ec2d`），`eq` 分支指向 `"legacy external"`（`0x29180f`），
随后日志打印 `"writable game folder: %s (%s)\n"`（`0x2917f0`）。

**判定条件只有一条：**

> `access(<外部files目录>/options.xml, F_OK) == 0`

存在 → 整个可写根目录（存档、配置、日志、mods）切到外部。
不存在 → 留在内部。

注意这是 `F_OK`，**只查存在性，不查可读性**。文件在但读不了，游戏照样切过去，
然后 XML 解析失败走默认配置 —— 表现出来就是“存档和设置全没了”。所以放文件时要顺手 `chmod`。

### 2.3 四种组合

| 内部 `options.xml` | 外部 `options.xml` | 实际可写根目录 |
|---|---|---|
| 有 | 有 | **外部**（内部被完全忽略） |
| 有 | 无 | 内部 |
| 无 | 有 | 外部 |
| 无 | 无 | 内部（并自动创建） |

只要外部那份在，内部那份既不读也不写。这也解释了为什么切换后内部文件 mtime 会冻结。

### 2.4 为什么改 `options.xml` 里的 `pathN` 没有用

很多人第一反应是直接编辑 `options.xml` 的 `<Mods pathN="...">`，把路径改成 `/sdcard/...`。
**没用**，因为它只是输出，不是输入。

读的时候确实全部收下（`Options::LoadOptionsFile`，`0x619154`–`0x619198`，无任何校验），
但紧接着 `0x6001fc` 那个函数会把这个列表**整个重建**：

```asm
0x600258  str   wzr, [x9, #0x10]         ; 清空 Options::mods 的 count
0x600288  ldr   x8, [x23, #0x20]         ; g_mods 内部数组
0x600294  bl    #0xbfb060                ; Mods::GetMod(path)
0x6002c4  bl    #0xbfb070                ; List<StaticString<512>>::Add
```

只有 `Mods::GetMod()` 能找到的（即本轮真的被 `LoadAllModsInFolder` 载入的）才会被写回。
`Options::Save` 再把重建后的列表落盘（`0x61a8a8`–`0x61a94c`，元素步长 `0x204`）。

所以手改 `pathN` 的结果永远是：运行一次，被覆盖回原样。

---

## 三、使用说明

### 前置条件

- 已安装 Door Kickers 2 安卓版
- 有办法把文件写到 `/storage/emulated/0/Android/data/com.khg.doorkickers2/files/`
  （root 文件管理器 / Shizuku / adb / 系统自带文件管理器都行，见下方说明）

### 步骤

**1. 先把游戏完整跑一次再退出**，让它生成内部 `options.xml`。

**2. 把本仓库的 `options.xml` 复制到外部 files 目录：**

```
/storage/emulated/0/Android/data/com.khg.doorkickers2/files/options.xml
```

用 root 的话：

```bash
su -c 'cp /sdcard/Download/options.xml \
  /storage/emulated/0/Android/data/com.khg.doorkickers2/files/options.xml && \
  chmod 666 /storage/emulated/0/Android/data/com.khg.doorkickers2/files/options.xml'
```

**3. （重要）把内部存档一起搬过去**，否则等于开新档：

```bash
su -c '
SRC=/data/data/com.khg.doorkickers2/files
DST=/storage/emulated/0/Android/data/com.khg.doorkickers2/files
for f in roster.xml campaign.xml mapsaves.xml unlocked.xml campaign_history.xml keybinds.xml; do
  [ -f "$SRC/$f" ] && cp -a "$SRC/$f" "$DST/$f"
done
cp -a "$SRC/data" "$DST/"
'
```

**4. 把 mod 放进：**

```
/storage/emulated/0/Android/data/com.khg.doorkickers2/files/mods/<你的mod>/
```

每个 mod 目录里必须有 `mod.xml`。

**5. 修权限（否则会报 `XML_ERROR_EMPTY_DOCUMENT`）：**

```bash
su -c 'chmod -R a+rX /storage/emulated/0/Android/data/com.khg.doorkickers2/files/mods'
```

**6. 强制停止并重启游戏。**

```bash
su -c 'am force-stop com.khg.doorkickers2; monkey -p com.khg.doorkickers2 -c android.intent.category.LAUNCHER 1'
```

**7. 验证。** 看日志开头：

```
Savegames folder: /storage/emulated/0/Android/data/com.khg.doorkickers2/files
Working dir: /
```

以及是否扫描到你的 mod：

```
Loading /storage/emulated/0/Android/data/com.khg.doorkickers2/files/mods/XXX/mod.xml
```

日志路径：外部 `<files>/log.txt`。

### 回滚

删掉外部那份即可，缓存随进程重建：

```bash
su -c 'rm /storage/emulated/0/Android/data/com.khg.doorkickers2/files/options.xml'
```

然后重启游戏，`Savegames folder` 会回到 `/data/user/0/com.khg.doorkickers2/files`。

⚠️ 注意：回滚后用的是**内部那份旧的** `options.xml`（切换时冻结的那一版），
不是默认值。如果期间在外部改过设置或装过 mod，回滚后不会带回来。

---

## 四、mod 管理界面（需要改包）

前三节解决的是"mod 放哪、游戏能不能读到"。但读到了之后，移动版**没有界面让你勾选启用/停用**。

原因很具体：`assets/data/gui/menus.xml` 里那个 mods 按钮是被注释掉的——

```xml
<!--
<Button origin="-160 0" tooltip="@menu_mods">
    <RenderObject2D texture="data/textures/gui/menu_mods_icon_normal.dds" blendMode="none"/>
    ...
    <Action type="TriggerEvent" target="GUI_GAME_MODS_SCREEN_OPENED"/>
    <Action type="Show" target="Menu_Mods"/>
</Button>
-->
```

但界面本体是有的：`assets/data/gui/mods.xml` 里 `Menu_Mods` 屏幕定义完整
（列表、启用按钮、返回、返回键处理都在，16 KB）。缺的只是**入口按钮**。

### 用这个项目补上入口

**[AnthonyDNB/DK2-Mobile-Mod-Support](https://github.com/AnthonyDNB/DK2-Mobile-Mod-Support)**

它的做法极简，只往 `data/gui/` 加一个 `moblie_mods_enabler.xml`（1313 字节）：

- 挂在 `GAME_GUI_LOADTIME_ACTIONS` 上，游戏加载 GUI 时把自己 `Show` 出来
- `OnOpen` 里用 `AddMeToParent target="Send Feedback"` 把自己塞进主菜单的
  "Send Feedback" 按钮（作者注释：直接挂 `Extra Buttons` 不行，因为那份有多实例）
- 点击时触发 `GUI_GAME_MODS_SCREEN_OPENED` 并 `Show Menu_Mods`

也就是：**它借用 "Send Feedback" 按钮的位置，在主菜单长出一个 mods 图标**。

### 为什么必须改包

那个 xml 要落在 `assets/data/gui/`，而 `assets/` 在 APK 内部，复制改不了。
注意是 **APK 内的 `assets/data/gui/`**，不是外部存储的 `files/data/gui/`——
外部 `files/data/` 只放 `maps_campaign` / `maps_random` / `maps_wip` 存档地图，
不会覆盖 GUI 定义（已实测：外部目录建 `data/gui/` 不生效）。

### 步骤

1. 取出 `base.apk`
2. 解包：
   ```bash
   apktool d base.apk -o dk2
   ```
3. 把 [data.zip](https://github.com/AnthonyDNB/DK2-Mobile-Mod-Support) 里的
   `data/gui/moblie_mods_enabler.xml` 放到：
   ```
   dk2/assets/data/gui/moblie_mods_enabler.xml
   ```
4. 回编并签名：
   ```bash
   apktool b dk2 -o dk2-unsigned.apk
   zipalign -p 4 dk2-unsigned.apk dk2-aligned.apk
   apksigner sign --ks TARGET.keystore --ks-pass pass:TOKEN dk2-aligned.apk
   ```
5. 先备份存档，再卸载重装（签名不同，不能覆盖安装）：
   ```bash
   su -c 'tar czf /sdcard/dk2-backup.tgz -C /data/data/com.khg.doorkickers2 files'
   adb uninstall com.khg.doorkickers2
   adb install dk2-aligned.apk
   ```
6. 启动后主菜单 "Send Feedback" 位置会出现 mods 图标，点进去就是 mod 列表。

### 提醒

- **卸载会清空内部 `files/`**（存档、`options.xml`、mods 全没了）。第 5 步的备份必须在卸载前做。
- 装好还原备份后要修属主，新装的 uid 可能和 `u0_a371` 不同：
  ```bash
  su -c 'chown -R $(stat -c %u /data/data/com.khg.doorkickers2) /data/data/com.khg.doorkickers2/files'
  ```
- 已经按第三节切到外部目录的话，卸载不影响外部那份，但**同样要按新 uid 改属主**，
  否则文件读不到，又会是 `XML_ERROR_EMPTY_DOCUMENT`。
- 游戏更新会换回官方签名包，得重新打一次。项目 README 也写了：
  KHG 正在做官方 mod 支持，这个 workaround 将来会过时。
- 那个项目 README 里的路径有两处笔误：写的是 `Android/data/com.khg.doorkicker2/mods`，
  包名少了 `s`，也少了 `files/`。实际是
  `Android/data/com.khg.doorkickers2/files/mods/`（本文实测）。
- 只做数据驱动的 mod（翻译、XML 数值、攻击类型）直接能用；带自定义单位、装备、
  GUI 的 mod 需要先把 DDS 纹理转成 ASTC，并把 GUI XML 按移动版布局改写，
  具体见该项目 README 的 "For Mod Developers"。

## 五、仓库里的 `options.xml`

这是一个**最小可用模板**，只保留 `path0`（内置简中语言包）：

```xml
<Options game="DoorKickers2" gameVersion="114" fileVersion="2">
    ...
    <Mods compat="35" path0="mods/localization_chinese_simplified"/>
    ...
</Options>
```

说明：

- `compat="35"` 必须保留。`Options::LoadOptionsFile` 会检查这个值，
  不等于 `35`（0x23）就跳过整个 `<Mods>` 段。
- `pathN` 写什么都行，反正会被重建。模板里只放内置语言包，等价于“没有装第三方 mod”。
- 其余 `<Video>` / `<Sound>` / `<Game>` 字段是默认值。
  **分辨率请按你自己屏幕改**，模板用的是 2400x1080 横屏。
- 想保留你原来的设置，直接用你自己那份 `options.xml` 复制过去也可以——
  这个文件只是“钥匙”，内容不重要，存在就行。

---

## 六、实测记录

同一台设备，DoorKickers2 1.14，两次冷启动对比。

**切换前**（外部无 `options.xml`）：

```
Savegames folder: /data/user/0/com.khg.doorkickers2/files
Working dir: /
Loading /data/user/0/com.khg.doorkickers2/files/mods/阿尔戈斯/mod.xml
```

**切换后**（外部放了 `options.xml`，内部那份同时存在）：

```
Savegames folder: /storage/emulated/0/Android/data/com.khg.doorkickers2/files
Working dir: /
Loading /storage/emulated/0/Android/data/com.khg.doorkickers2/files/mods/CQB 迷城：Labyrinth/mod.xml
Loading /storage/emulated/0/Android/data/com.khg.doorkickers2/files/mods/ExtProbe/mod.xml
Loading /storage/emulated/0/Android/data/com.khg.doorkickers2/files/mods/XP Farm/mod.xml
```

外部目录下的 mod 全部被扫到，且游戏把结果写回了外部 `options.xml`：

```xml
<Mods compat="35" path0="mods/localization_chinese_simplified"
 path1="/storage/emulated/0/Android/data/com.khg.doorkickers2/files/mods/XP Farm"
 path2="/storage/emulated/0/Android/data/com.khg.doorkickers2/files/mods/CQB 迷城：Labyrinth"/>
```

同时内部 `options.xml` 的 mtime 停在切换前那一刻，全程未被打开。

---

## 七、常见问题

**Q: 报 `XML_ERROR_EMPTY_DOCUMENT Line number=0`？**

A: 这不是 XML 格式错，是**打不开文件**。`Line number=0` 就是证据——
连第一行都没读到。真实原因通常是权限：mod 目录属于 `u0_a0:media_rw`（mode 770），
而游戏跑在 `u0_a371` 下，不在那个组里 → `EACCES` → 空文档。

```bash
chmod -R a+rX <files>/mods
```

同一个错误也会出现在 APK 内置的 `localization_romanian` 上——那个 `mod.xml`
在 assets 里本来就不存在，正好印证了“打不开”这个语义。

**Q: 必须 root 吗？**

A: 写入 `Android/data/<包名>/` 需要。Android 11+ 对第三方应用屏蔽了这块 SAF，
但**游戏进程自己的命名空间完全正常**，所以只要文件能放进去，游戏那边没问题。

改包（第四节）不需要 root，只需要一台 PC 装好 apktool 和 Android SDK build-tools。

**Q: 能只改 mods 目录、存档留内部吗？**

A: 不能靠这个开关。`getcwd()` 是唯一的，切换会把存档、配置、日志一起带走。
要拆开只能改二进制（把 `0x600114`/`0x600140` 的 `"mods"` 换成外部绝对路径），
收益不大且每次更新都要重打补丁。

**Q: 游戏更新后还有效吗？**

A: 这是引擎级行为（DoorKickers2 用的是自家引擎 + 这套 `OS_*` 抽象），
只要更新后 `OS_GetWritableGameFolder` 的判定逻辑不变就继续有效。
失效的话用同样的方法重新定位即可：搜 `"%s/options.xml"` 附近，
或者搜 `"legacy external"` 这个字符串。

---

## 八、许可

MIT。`options.xml` 是游戏自己生成的配置文件，不含游戏资源。
`libdoorkickers2.so` 的分析结论（地址、符号）属于互操作性研究，仓库不含任何游戏二进制。
