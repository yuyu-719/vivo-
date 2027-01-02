# 更新日志 · ChargeBoost 满血充电

> v1.0.5 及以前由原作者 **YG** 维护；**v1.1.0 起全部版本均为鱼鱼同一人维护**
> （机型适配 → 通用化 → 合并作者充电策略 → 奶蛙界面 → 性能优化 → 场景/统计）。
>
> 中途出现的多个分支（v1.4.8 / v1.5.9 / v1.6.0 等）是同一作者在不同设备/模型上并行推进的迭代，
> 最终统一合并到当前主线，版本号连续，不是两套东西。

> **最新：v2.8.16** —— 紧急修复 `v2.8.15` 普通版一体包与独立 APK 因混入 sealed 校验版 `cbctl` 导致界面显示「`KernelSU · status 输出非法` / 运行方案 读取中...」的问题；改用未封签 `cbctl` 并增加构建期防呆断言，确保普通版一体包与独立 APK 100% 正常出数与切换内核页。
> 详见下方 v2.8.16 条目。

## v2.8.16 · 紧急修复普通版 status 输出非法（sealed 误混入修复）

- **核心修复**：修复 `v2.8.15` 在构建普通版 O7 一体包与内置内核页 APK 时误复制了 sealed 封签版 `cbctl`、导致 `cbctl status` 校验 `core-manifest` 失败并报「`status 输出非法`」的问题；
- **构建防呆**：统一从作者未封签构建产物提取 `cbctl` 并清理多余封签清单，打包脚本增加运行时自检断言。

## v2.8.15 · 独立 APK 内置完整内核页 · 临时 Root 免重启热生效与 KHS 自动补跑

- **普通版独立 APK 内置完整 `o7/` 内核页**：
  - `ChargeBoost-v2.8.15.apk` 现已内置 `o7.html`、顶部「充电 / 内核」标签、`cb-kofix` 与 28 模板双模 KO，`LocalHttpServer` 对所有 `.html` 页面注入状态栏安全区与原生桥接；
  - GitHub Release 统一提供完整一体包与内置内核页的独立 APK，杜绝下错无内核页精简包。
- **临时 Root 免重启全链路加固**：
  - KHS 登记状态改为按当次开机 `boot_id`（`khs.boot_id`）判定，彻底修复临时 Root 重启后再获取 Root 时因残留旧 `khs.log` 跳过在线补跑 `write_khs` 导致 `insmod phase1 blocked` 的问题；
  - `customize.sh` 与 `WebRootSync.java` 在开机态覆盖安装时自动按 `wd.pid` 清理旧看门狗、整目录同步 `o7/`（保留原 `config.conf`）并无缝拉起新版守护进程。
- **构建防呆**：一体包构建脚本改为直接从 Cargo release 产物复制 `cbctl` 并做字节级一致校验。

## v2.8.14 · SOC 主控满血直线 · 硅碳动态 vfloat 护栏 · PPS 防 OCP 跳电

- **SOC 电量百分比主控曲线（一条直线、告别 4.2V 误降流）**：
  - `pmic-votable/DCHG_FCC` 改为按电量百分比控流：**0%~70% 满档直线**，70%→90% 平滑线性退坡至 `5.0A`，≥92% 自动释放交回原厂 CV 末端；
  - 彻底根治大电流内阻压升（`I×R`）在 4.26V~4.41V 附近导致的提前掉速与 45W↔71W 锯齿震荡。
- **动态 `vfloat` 过压硬护栏（原生兼容 4.55V 硅碳芯与老款 4.45V 电芯）**：
  - 自动读取 `bat_vfloat_mv` / `vfloat_voltage` / `voltage_max_design`，电压仅作过压硬兜底（不参与中段提前降流），根治 V2408A 等双电芯硅碳机型在 SOC 45%（8.89V）刚接管 2 秒就被误踢回原厂 16W 的问题。
- **硬件协议上限防跳电（根治 PPS 100W OCP 重启）**：
  - `DCHG_FCC` 接管前自动读取 `DCHG_FCC/status` 中的 `ADAPTER_POWER_EVENT` / `CABLE_POWER_EVENT` / `CABLE_USB_TEMP_EVENT` / `FCHG_IC_CUR_LIMIT_EVENT` 以及同级 `PROTOCOL_POWER_IBUS`（留 4% 裕量），并增加单电芯 PPS ≤100W `14.5A` 兜底，只绕过软件/亮屏温控、绝不撞穿充电头硬件 OCP。

## v2.8.13 · 修复单电芯 50W 投票器自我踢下线 · 修复免 KHS 直插状态显示错误

- **核心充电修复（单电芯稳冲高功率不再掉回 34W）**：
  - 精准区分双电芯（`vbat >= 5.5V`）与单电芯机型：单电芯由 `pmic-votable/DCHG_FCC` 接管后，即使功率冲破 50W~85W 且进入线性退坡期，也持续保持稳态控流直至 `4.42V` 锂析出安全红线，根治 UFCS 90W / PPS 100W 冲到 51W 后 6 秒掉回 34W 的问题；
  - 200W 双电芯（`vbat >= 5.5V`）防反向限流保护 100% 保留。
- **界面显示修正**：
  - 内核页针对已通过免 KHS 直插生效的高通 / 临时 Root / 6.6 机型，自检条与状态徽章直接绿标显示「免 KHS 直插 ✓ / 免 KHS 已就绪」，不再误报「KHS 待重启 / 需重启登记 KHS」；
  - 同步更新 `module.prop` 描述为 28 模板双模 KO 与内置 APK 自动安装说明。

## v2.8.12 · 高通 KO 原生适配 · 修复永久 Root 开机 KHS 早退 · 修复 PPS 投票器掉流

- **高通 OriginOS 7 KO 原生适配（32 个 KO 全量重编）**：
  - Phase 1（`cb_o7_em_unlock`）：遇到无天玑 `vfcs_misc_core` 缓存符号的高通平台时自动跳过缓存同步，直接完成 `em_authorized` 门禁解锁并返回 `RESULT=OK`；
  - Phase 2（`cb_o7_tune`）：将 `chip / fbon / sp_fbon / bthr / fv` 改为独立安全锚点探测与生效（含还原分支），高通平台即使 `chip` 偏移不同也能继续安全生效亮屏表、主板温度墙与 FV 调参。
- **修复永久 Root 开机未登记 KHS 白名单（关键修复）**：
  - 修复正式版 `post-fs-data.sh` 中 `o7/post-fs-data.sh` 位于 `[ -f "$DATA/config.conf" ] && exit 0` 之后导致已配置设备重启后跳过 `write_khs` 登记的问题，iQOO 15T（`V2564A`）等永久 Root 设备重启即可自动登记激活。
- **修复 PPS 协议 `DCHG_FCC` 4 秒自我踢下线 + 强化 `cb-kofix`**：
  - 低功率压流态（`< 50W`）下投票器接管后持续保持线性控流，同时完整保留 200W 双电芯防反向限流保护；
  - `cb-kofix` 新增 `SYS_init_module` 内存直插兜底、`check-compat` 全维度 `struct module`/CRC/kCFI 校验与刷入自动清理旧对齐缓存；内核页「导出诊断日志」同步补齐 `O7_KERNEL_ADAPT_DIAG` 抓包。

## v2.8.11 · 模块+APK 自动合包 · 28 模板 Kprobe 优先对齐（修复 O7 临时 Root `no_kallsyms`）

- **模块与独立客户端 APK 合包**：
  - `ChargeBoost-v2.8.11-arm64.zip` 现已内置独立客户端 `app/ChargeBoost.apk`；刷入模块时自动静默安装桌面客户端，Recovery 刷入则自动排入下次开机进入桌面后补装，省去单独下载安装 APK 的步骤。
- **`cb-kofix` 升级至 28 模板（Kprobe 双模优先对齐）**：
  - 新增 14 组 Kprobe 双模 KO 模板并内置 Android 6.12 / 6.6 GKI 冻结 KMI CRC，在内核态直接通过 `register_kprobe` 解析 `kallsyms_lookup_name`；
  - 彻底解决 OriginOS 7 `hks-dfd` 强制锁死 `kptr_restrict=2` 导致 `V2546A` 等高通 / 临时 Root 机型自动对齐后报 `RESULT=SKIP reason=no_kallsyms` 的问题；
  - 升级刷入时自动刷新旧版 No-Kprobe 对齐缓存，无需手动清理。
- **开机与临时 Root 稳定性修复**：
  - 修复正式版 `service.sh` 中 O7 KO 启动钩子位于 `exec cbctl boot` 之后导致开机未触发的问题；
  - 新增临时 Root 遇 `Operation not permitted` 时自动补跑 `write_khs` 兜底重试；一键反馈诊断包继续内置未适配内核自动抓包。

## v2.8.10 · O7 可逆双 KO 正式合入 · 极简一键情景 · 投票器平滑控流

- **OriginOS 7 可逆双 KO + 自研 `cb-kofix` 正式版**：
  - 内置 `6.12.81` / `6.12.58` 双 KO 及 14 套 No-Kprobe 通用模板（覆盖 5.15 / 6.1 / 6.6 / 6.12 与自定义 GKI 内核），未匹配内核自动安全降级走免 KO 通道；
  - 内核页全面精简为 **3 张一步到位情景卡**（日常护电 75℃ / 亮屏快充 12A→9.5A·80℃ / 极限满血 15.6A→11A·82℃），开机开关拨动即保存，还原原厂同步清零配置并支持连续点击；
  - 打通 **O7 KO ↔ `cbctl` 主板硬门限双边联动**（按本次开机 `boot_id` 校验，抬升至 80℃/82℃ 后参数页与护栏同步生效，还原或重启自动回落 75℃）。
- **充电核心与稳定性修复**：
  - **投票器平滑线性爬坡（防 45W↔75W 过山车）**：`4.26V→4.41V` 线性退坡 + 闭环斜率阻尼（`+1200/-1800mA/tick` + `250mA` 死区）；
  - **防 200W/120W 双电芯反向限流**：修复 `V2304A`（iQOO 11S）等机型插线启动期误抢占压流至 65W 的问题；
  - **无效板温占位跳过**：修复 `V2546A` 等机型 `≤5.0℃` 假板温节点，自动回退真实主板温度；
  - **5 档功率标签统一**：精简充电方案与手动档位为「边玩边充 ~35W / 日常快充 ~55W / 满血快充 满功率 / 狂暴顶满 极限 / 原厂托管」。
- **WebUI 体验全面打磨**：
  - 彻底修复浅色/深色模式跨页切换闪屏；修复顶栏吸顶遮罩防撞状态栏、Toast 高不透明度清晰可读、情景卡动态高亮；
  - 升级多签名极速探桥（兼容 SukiSU Nova / KsuWebUI / 独立 APK）+ 5 级退避自动重连 + Android toybox 安全 JSON 转义，根治偶发「未连接」。

## v2.8.9 · 恢复并升级高压充电加速（适配 iQOO 12 Pro / iQOO 13 等机型）

- **高压充电加速回归并增强兼容**：
  - 恢复 `cbctl boost` / `cbctl booststop` / `_boost` 后台脉冲序列与 WebUI「高压充电加速」卡片及「插线自动高压加速」开关（默认关闭，与档位争取互斥）；
  - 放宽机型节点准入：除保留 `cms_class/chg_opt`（iQOO 12 / 12 Pro、Neo9 Pro 等）完整寄存器脉冲外，对无 `chg_opt` 但具备 `switch_state` / `debug_force_bypass` 的 **iQOO 13（V2408A）** 等机型自动跳过 `chg_opt` 并执行 `switch_state` 锁定、旁路脉冲与 `fcc`（含 O7/Android 17 `pmic-votable/DCHG_FCC` 回退）；
  - 保留全套安全护栏：超温（`bst_bt_stop` / `bst_it_stop`）、高电量（`bst_soc`）、拔线、护栏跳变或手动停止时立即还原全部节点与权限。

## v2.8.8 · 免 KO 自动破除亮屏 / UFCS 限流（V2509A 适配）

- **亮屏温控 / UFCS 软顶自动升级接管**：
  - 针对 `V2509A`（`mt6993 / 6.12.81`）等 `fchg_fcc_ma` 虽可写回读 `15600mA`、但实际电流仍被内核 `INTELL_CHG_EVENT`（亮屏表 7.7A）或 `UFCS` 协议（8A）MIN 投票死锁在 ~33W 的场景：在 `fchg_fcc_ma` 连续重刷 2 次仍未恢复功率时，自动升级由 `pmic-votable/DCHG_FCC` 接管破除压流，**无需刷 KO**；
  - **严守低温防析锂底线**：仅当电芯温度 `≥ 22.0℃`、单芯电压 `< 4.42V` 且 `SOC < 92%` 时允许升级接管；若背夹制冷过猛导致电芯低于 `22.0℃` 或进入 CV 末端，立即自动释放交回原厂保护。

## v2.8.7 · OriginOS 7 / Android 17 debugfs 按需自动挂载（V2408A 适配）

- **自动挂载 `debugfs` 激活免 KO 投票器通道**：
  - 当系统默认未挂载 `debugfs`（如 V2408A / Android 17 / `6.6.127`）时，自动按需挂载 `debugfs` 至 `/sys/kernel/debug`（失败时回退私有目录 `/data/adb/chargeboost/.debugfs`），并即时发现 `pmic-votable/DCHG_FCC` 破除 `USER_FCC_EVENT` 限流；
  - `fchg_fcc_ma` 写入失败时自动触发一次实时重探，无需等待 `probe.cache` 过期；
  - 卸载脚本同步遍历所有 `debugfs` 挂载点清零 `force_active=0`，并在清理数据目录前安全卸载私有 `.debugfs` 挂载点。

## v2.8.6 · OriginOS 7 / Android 17 免 KO 满血支持与防析锂硬件护栏

- **OriginOS 7 / Android 17 免 KO 安全后备通道（`debugfs/pmic-votable/DCHG_FCC`）**：
  - 自动分级路由：原生 `/sys/class/vfcs_class/fchg_fcc_ma` 正常时继续优先走原厂 `USER_FCC_EVENT` 通道；仅当新系统 `em_authorized` 门禁拦截或节点缺失时，自动扫描 `/proc/mounts` 动态挂载的 `debugfs` 并无缝回退至 `pmic-votable/DCHG_FCC`（兼容 `6.12.81` / `6.6.127` 等最新内核，免 KO、免重启生效）；
  - **硬件级防析锂三重红线**：电芯温度缺失或 `< 15.0℃` 绝不强制并立即释放；自动区分单/双电芯执行高电压阶梯降流（`4.20V→10.0A` / `4.28V→7.5A` / `4.35V→5.0A`），`≥ 4.42V` 或 `SOC ≥ 92%` 自动释放交回系统走原厂 CV 末端；
  - **全路径零残留清理**：拔线、满电维护、主动旁路供电、切回纯原厂 `stock`、三传感器过温护栏、断充退避、停止及卸载脚本均立即清零 `force_active=0` 与 `force_val=0`。
- **诊断与遥测同步完善**：
  - 适配诊断页（`adapt`）、节点列表（`nodes`）与实时遥测/悬浮功率窗全面识别 `pmic-votable/DCHG_FCC` 后备通道，不再在无 `fchg_fcc_ma` 的 OriginOS 7 机型上误报「缺 FCC 节点」。

## v2.8.5 · V2618A 亏电跳电根治、跨模块 CV 锁、APK 安全与性能优化

- **V2618A（iQOO Neo12 / canoe / Android 17）真机适配与亏电保护**：
  - **狂暴档恢复硬件深亏电底线**：保留狂暴档取消 1~5% 软预充与 80~100% 尾段缓降，但真实电芯 `< 3.30V` 强制进入严格预充（`fcc <= 2500mA` + 释放 `iin`，回升 `>= 3.35V` 施密特滞回解除），彻底根治低电切狂暴触发 `vfcs: fchg exception` 33 秒死循环倒掉电；
  - **连续 `fchg exception` 自动退避与限流雷达修复**：120s 内连续捕获 ≥2 次 `fchg exception` 自动进入 60s 安全退避（`fcc <= 2500mA`）；充电中出现 `Discharging`、退避态或卡 5V `fast=0` 时，限流雷达不再误报「正常快充中」；
  - **CMS IC 温感探测优化**：优先探测 `cms_class/chg_temp` 与 `chg_pmos_temp`，避免在 V2618A 上回退 `thermal_zone` 及反复读取 `charge_sub_temp` 刷屏 `chg_sub_therm channel NULL`。
- **与 `vivo-cap-unlock` 跨模块联动加固**：
  - 探测 `vivo_cap_unlock` 时校验 `disable`/`remove` 标记并兼容 `modules_update`，杜绝禁用解容模块后被反向拉活；
  - 对 CV 写入与还原段加跨模块共享 `flock` 锁 `/data/adb/.vivo_cv.lock`，先写 CV 再打 `mk.cv` 后通知，消除 TOCTOU 覆盖竞态。
- **伴生 App 与 WebUI 稳定性、安全及性能优化**：
  - 修复 `WebRootSync` 回滚态（`state=rolled_back`）短路版本号导致后续高版本 APK 无法覆盖内置核心的问题；单 APK 切外部模块前自动停旧 `runtime` 守护进程，并以 `runtime.staging` 原子替换部署；
  - `WebAppBridge` 全部 OTA 接口补齐同源校验；`OtaUpdater` 增加官方 HTTPS 域名与 GitHub Release 302 资产 CDN 白名单并强制 APK OTA 校验非空 SHA-256；`ShortcutActivity` Android 14+ 改用 `getLaunchedFromPackage()`；移除日志中的 `bgToken` 与相册路径；
  - `LocalHttpServer` 增加 `index.html` 内存缓存、缺失 Host 拦截与常量时间 `bgToken` 校验；`ChargeWidgetProvider` 去除外部可触发的 `ACTION_REFRESH` 并增加 diff 节流；`FloatingHudService` 收到广播后延后兜底轮询缓解抢锁；`RootShell.execRawBytes` 超时关流回收线程；WebUI 按当前 Tab 懒更新、`localStorage` 10s 节流；`app/build_apk.sh` 升级支持 `aapt2`。

## v2.8.4 · 全栈安全与稳定性加固、亮屏 17W 根治、解容双向联动与 CV 雷达防误报

- **快充覆盖与限流雷达根治**：
  - **`vfcs_class/fchg_fcc_ma` 幽灵回读重激活**：引入会话级 `fcc.armed`、`fcis 0→1` 切入直充自动重刷与 `req_mismatch` 自愈机制（排除 CV 恒压区误触发），并在交回系统时为 `orig=0` 的 `fchg_fcc_ma` 写回 `0` 释放覆盖投票，彻底根治 V2502A / SM8850 亮屏狂暴档被 `INTELL_CHG_EVENT` 锁死在 17W 的问题；
  - **限流雷达 CV / 全智能防误报**：排除已被 `DEBUG_FORCE_CLIENT` 覆盖或进入 `>=4.48V/cell` CV 平台的 `USER_FCC_EVENT` 周期日志，按实际下发 `eff_want` 判定，不再把正常恒压收流或全智能自降流误报为「亮屏/系统温控限流 (3000mA)」。
- **与 `vivo-cap-unlock`（vivo 电池解容）轻量双向联动**：
  - 新增 `cap_unlock` 双向探测与毫秒级唤醒（`vcap.link.sig` 状态翻转门控 + 8s 防抖防丢帧 + 短命 `sh` 托管零僵尸进程），同步覆盖温度护栏、旁路直供、电量上限、满电维护退出与拔线清理；
  - 优先继承解容备份的出厂 CV 基线避免污染 `orig.conf`，限流雷达与诊断包支持 CV 礼让冲突预警与底部低压预充联动提示。
- **全栈安全、控流与伴生 App 深度加固**：
  - **OTA 与干跑安全**：`--legacy` 拒绝伪造 Ed25519 签名、`phase=pending` 中断安装改为自动回滚保护 `prev` 备份、前置 `ota.lock` 消除 TOCTOU、`is_safe_dryrun_path` 阻止干跑变量指向 `/data/adb` 与 `/system`；
  - **控流与看门狗**：新增 `offline_cleaned` 消除拔线待机每 5 秒重复写 `off.ts` 损耗闪存；修复 `thermal_zone` 低温 m℃ 换算、`pred.rs` 斜率单位 10 倍误差、`safety.rs` 三通道回差互相污染、`app_profiles` 生效、`estimate_eta` 功率回退公式、配件异常通知去重与 `0.0℃` 低温防析锂保护；
  - **WebUI 与独立 App**：统一 `shQuote()` / `escHtml()` 阻断命令注入与存储型 XSS、修复液态玻璃模式对比度与 OTA UI 状态机；加固 `ShortcutActivity`、`WebRootSync`、`OtaUpdater`、`LocalHttpServer`、`RootShell` 与 `FloatingHudService`。

## v2.8.3 · 一键赞赏双通道、充电报告 2.0、机型战绩卡、奶娃版瘦身与全栈 6 层底层审计

- **一键赞赏双通道（设置 → 支持作者）**：
  - **支付宝一键赞赏**：内置收款直跳链接，通过 `alipays://` Scheme 一键直达支付宝付款页，未检测到支付宝时自动复制链接并提示；
  - **微信存码并扫一扫**：自动将内置微信赞赏码保存至 `/storage/emulated/0/Pictures/ChargeBoost/` 并调用 `MediaStore scan_file` 置顶为相册第 1 张，同步直达微信扫一扫（异常时自动回退微信首页 / 相册提示）。
- **充电报告 2.0、适配战绩卡与通知/计划精细化**：
  - **充电瓶颈拆解条 & 头线横向对比榜**：报告总览、分组卡及单次会话均直观展示满血快充/温控降流/恒压尾段/旁路限流时长占比，多组充电头/线材自动综合评分 PK 排名，并打通报告内单次会话「查看曲线」直跳；
  - **脱敏机型适配战绩卡**：适配向导与曲线页支持一键生成 1080×1280 暗色液态玻璃晒图/建档卡（仅含脱敏机型/平台/DT 上限/电荷泵/峰值功率/分段耗时，不含任何隐私码），支持存相册直接发群；
  - **出发计划动态估算提前补满 & 通知 4 项分项控制**：`plan_lead=0` 支持按剩余电量与电芯容量自动倒推补满时间（区分 CC 与 80%→100% CV 慢尾段）；`cbctl notify-mask` 支持按「充满/停充」「过温/头温」「旁路直供」「跳电/慢充」4 项独立开关；
  - **独立「充电头过热防跳电（`adp_guard`）」开关**：参数页新增独立开关控制模块侧 80℃ 充电头前瞻微降流（默认开启防撞原厂内核 85℃ 硬断线），关闭后彻底移除模块侧充电头软件温度墙而不影响电池/主板护栏；
  - **狂暴档极致放开与散热器强制确认**：狂暴档彻底移除 1~5% 预充限流、80~100% 电量阶梯/100% Charging 提前砍流、制冷背夹低温限流、板温/头温/输入软护栏与掉档降流，全程顶格直冲至硬件 BMS 上报 `Full`；前端开启狂暴档强制弹出「必须佩戴制冷散热器，否则后果自负」二次确认；
  - **诊断取证增强**：修复 `Telemetry.htccc` 回读并新增 `SYSFS_INTEGRITY` 节点劫持/挂载冲突检测。
- **「奶娃版」更名、无损体积瘦身与测试加固**：
  - 原用户版正式更名为**「奶娃版」**（`ChargeBoost-v2.8.3-奶娃版-rust-arm64.zip`）；
  - arm64 `cbctl` 启用无损退栈表裁剪与 AArch64 Machine Outliner（直降 ~50 KB），WebUI 构建启用词法级无损注释/缩进裁剪（直降 ~75 KB），奶娃版词典采用无损压缩打包；更新 Playwright 端到端冒烟测试与 iQOO 15 Ultra 真机脱敏 fixture。
- **全栈 6 层底层深度审计与边界缺陷修复**：
  - **控制引擎与安全策略**：修复 `pi_board_target` 在 `want_ma < 2000` 时的 `clamp` panic 与 120W 9V `iin_9v` 上限；`OrigStore` 自动感知跨进程 `orig.conf` 变更；`precharge` 2S 电芯判定线收紧至 `4.8V` 覆盖深亏电；`step_bms_fb` 修复被旧 `cap` 锁死不恢复；`scene_unlock` 兼容任意非 0 原值；驱动正常钳制（`PutResult::Clamped`）不再误增 `bad.fcc` 且始终允许下调电流；`thermal_unlock` 严禁冻结主板温度所在热区；`soc_hold`/`full_enforce`/旁路优先级与 `sysdc.retry` 竞态全面加固；
  - **看门狗、遥测、OTA 与报告**：`pid_alive` 识别僵尸进程并由 `_boot` 定期 `waitpid` 回收；`boot` 增加 `flock` 单实例锁与停止响应；近温控线抑制轮询拉长；修复 `usb/type` 多词活动括号解析、`cms_class/avg_current_now` 单位与 `curr.sign` 路径绑定；修复 PD 3.0 PPS APDO 电压/电流位域；核心 OTA 校验 `tar` 条目类型禁符号链接、每个镜像内强制验 SHA-256 与 gzip 魔数、保护钩子改用非 `exec` `__guard-arm` 与单调时钟；修复 `kprobe_events` 追加写入防清零其它探针；
  - **模块脚本与独立 App**：修复卸载脚本跳过多余回退与恢复 `.uepp_orig` 权限；`ChargeEventReceiver` 收窄为 `exported="false"` 防第三方伪造并加 `goAsync()`；`RootShell` 独立会话执行 OTA/长命令并修正 `scene` 字段路径；APK OTA 校验包名与签名证书；`LocalHttpServer` 为 `/custom_bg.jpg` 增加单次会话令牌并补齐 `execTimeout` 透传；修复 `WebRootSync` 同版本覆盖与 `FloatingHudService`/`PlugIsland` 竞态；
  - **WebUI 契约与安全**：修复 `charge-report` 组会话 ID 映射、1 会话组计数被强转为时间戳与发现数重复计数；全面转义充电头/跳电/体检等动态 `innerHTML` 防 XSS；修复 `pollOnce` 并发乱序与 `S.fail` 重置时机、`00:00` 定时、`app_game_mode=0` 误高亮、0% 液态玻璃持久化、海报兼容旧 WebView `roundRectPath` 与分片失败中止。

## v2.8.2 · 「狂暴」档、75℃ 原厂温度墙对齐与 4 项防跳电自愈升级

- **新增「狂暴（`rage`）」模式 / 预设 / 充电头偏好**：
  - 彻底跳过软件侧 SOC 电量阶梯（`soc_cap`）、高电量功率帽、插线 6A 软启动、自动应用层与板温 PI 软控流，直接顶格请求本机 DT 最大 `fcc` 并开启 `htccc_off` 与亮屏解锁；
  - `SOC < 5%` 预充在狂暴档下按真实电芯电压判定（仅 `< 3.25V/芯` 真亏电时释放原厂 `iin` 并稳流 2.5A 保护，抬过 `3.35V/芯` 即满速起飞）；
  - 严格保留硬件安全底线：100% 满电截止维护、硬件主板硬护栏（`hard_board`）、用户当前温度护栏阈值与硬件 BMS/CV 恒压防过充。
- **满血主板温度墙对齐原厂 75.0℃**：
  - `hard_board_dc` 不再暗扣 1.5℃（由 73.5℃ 对齐原厂 DT 75.0℃，`board_thr=700/650` 同样精确对齐 70.0℃/65.0℃）；满血/狂暴档 `htccc_off` 不再在 73.5℃ 提前交回原厂温控；板温 PI 平衡巡航提至 73.0℃、激进背夹 74.0℃、应急压流线收紧至门限前 0.5℃。
- **4 项不靠盲目降功率的防跳电与自愈升级**：
  - **护栏最短冷却期（15 秒防乒乓）**：自动轮询进入温度护栏后至少稳定冷却 15 秒再退出，消除 5 分钟内来回弹跳 9 次反复冲击电荷泵；手动切模式（`force`）仍立即生效；
  - **护栏退出软爬坡（+3000 mA/s，约 4~6 秒）**：退出护栏不再瞬间把请求电流从 2.5A 砸回 17.6A，消除瞬时电流阶跃诱发的 OCP/OVP 跳电；
  - **充电头温度（`adapter_temp`）前瞻预警与微降流**：直读 `stm32_debug/adapter_temp`，80℃ 前 0 干预，80~84.9℃ 在触达原厂 85℃ 硬断线锁死前做 90%/82%/72% 微降流保不断链并在 81℃+ 推送通知，同时纳入限流雷达诊断；
  - **跳电冷却自动复活**：若充电头/主板触发驱动 `EXCEPTION_EVENT` 导致功率被死锁在 ~35W，跳电 90 秒后且三温完全回落持续 60 秒（充电头 ≤72℃、主板 ≤65℃、电池 ≤41℃、SOC ≤70%）时，自动软重握手一次解除死锁（每次插线最多触发 1 次）。
- **底层修复与全智能 3.0 实机调优**：
  - **修复 1%~5% 低电量充半小时问题（适配硅碳电池低电压平台，释放 `iin` + 滞回分段预充）**：彻底取消掐死整机 5W 输入的 `iin=1000mA` 限制，兼容 1S/2S 及硅碳负极（X300 Pro / iQOO 15 Ultra 等 `1%~4%` 电压仅 `3.17~3.42V`），仅在真亏电（`< 3.25V/芯` 或电压不可读）时释放原厂 `iin` 并稳流 `fcc≤2500mA`（~10~12W）防 1% 强拉 2:1 电荷泵跳电；抬升至 `≥ 3.35V/芯` 自动切入 `6000mA`（~22~25W）柔充（含施密特滞回，免疫 9V 握手瞬跌不抖动），达 `3.50V/芯` 或 `5%`（狂暴档脱险即放行）直接全速快充，1%~5% 从 30 分钟缩短至 1~3 分钟；
  - **修复全智能电芯 PI 锯齿振荡（35W ↔ 6W 过山车）**：升级为带 ±0.3℃ 舒适死区、双向斜率阻尼（降温立即刹车、升温提前稳流）与 35% 巡航保底（距硬线 ≥1℃ 不砸穿至 6W）的 PI-D 控制器；
  - **修复模块自身控流被误判“功率掉档”与 BMS 误退让**：全智能温控/爬坡压流统一置位 `self_lim.ts`，`handle_drop` 在当前 `fcc < 85%` 顶格时不再误砍 `eff.fcc`；`step_bms_fb` 在 `smooth_up` 爬坡期或 `t.fcc` 未到位时不再拿平滑前高目标误判 BMS 拒充；
  - **修复热换头误判劫持模式**：过滤高压在线态（`>=7V`）`adp=0↔100W` 节点闪变（100W PPS/降流瞬态），并在内核跳电（45s 窗口）或温度护栏期间抑制热换头误报，不再误删用户手动锁 `charger.manual` 强行覆写 `stock`；
  - **看门狗内核级单实例锁**：主循环新增非阻塞 `flock` 独占锁（`loop.flock`），彻底消除并发拉起时双 `cbctl _loop` 竞态抢写节点；
  - **修复 `usb/current_now` 微安量纲误判**：当回退读取 `usb/current_now` 在 `15000..99999` 区间（如高通机型 `86000 µA = 86mA`）时正确换算为 mA，消除黑匣子把 86mA 误报成 `86000mA` 过流跳电的问题。

## v2.8.1 · 过温主动降温热修、手动切换优先与空通道温感回退

- **【高危安全修复】过温护栏改为“主动降流降温”，严禁反向恢复 `fchg_fcc_ma` 高值**：
  - 修复在 SM8850（`V2618A` 等出厂 `fchg_fcc_ma=17600mA`）机型上，夜间（16W）/ 均衡（50W）/ 全智能（36W）触发温度护栏后，`release_to_system` 把 `fchg_fcc_ma` 反向写回 `17600mA` 导致功率反飙至 74~75W、电池飙至 50~58.8℃ 且锁死后续所有切换的严重问题；
  - 触发电池/IC 过温护栏时改为释放所有解锁节点（`htccc`/`scene_dis`/`user_custom`/`therm_unlock`），同时**主动将 `fchg_fcc_ma` 钳制至 2500mA（主板硬护栏 2000mA）** 温和降温，且维持期间每轮复核压制外部抬高并立即响应更低手动目标；退出护栏后全智能从安全电流平滑爬升；
  - 切换 `stock`（原厂）或 `off`/`restore` 时同步清除 `guard.flag`/`guard.reason`，纯原厂模式彻底放手不干预节点。
- **【体验修复】手动切换模式/预设绝对优先**：
  - 插电期间用户手动切换场景（`scene`）、预设（`preset`）或手调 `fcc`/`smart`/`bypass_mode` 时，写入本次会话手动锁（`charger.manual`，拔线或热换头时自动清除），避免看门狗重启或充电头指纹晚识别后被充电头偏好自动覆写；
  - 手动切换场景/预设时自动关闭 `scene_auto`（自动时段），避免 3 秒后被自动时段切回夜间模式。
- **【适配修复】剔除 `cms_sub=0` / `wlc_therm=0` 空通道哨兵**：
  - 区分电池温度（允许 `0.0℃` 低温）与辅助温度（IC/主板/无线线圈严格要求 `>0`），修复 `V2618A` 等机型内核 `chg_sub_therm channel NULL` 返回 `0` 时误判为有效 `0.0℃` 并阻断 `thermal_zone`/`connector` 回退的问题。
- **【细节清理】`mid`/`cool` 场景对齐 `preset`**：不再硬写 `iin=3000/2000` 与 `vin=11000/9000`（统一置 `0` 仅走 `fcc` 控流），避免高通机型切均衡/冷静时多余触发 `iin` 节点回读 0 报警。

## v2.8.0 · 全智能 3.0、充电头识别二期与异常充电恢复

- **全智能 3.0 控温算法**：
  - 电芯与 IC 温度彻底解耦（IC 按 `ic_stop` 独立 58→70℃ 曲线），修复 43~55℃ 正常快充 IC 温度误套电池曲线降流；
  - 电芯升级闭环 PI + 斜率前馈巡航：亮屏握持自动比熄屏低 2.0℃（39.5℃ vs 41.5℃），制冷背夹自动放宽巡航余量；
  - 66%→80% 连续线性过渡衔接 80% 20W 尾段，消除 79→80% 功率断崖；高置信度/手动小功率头按实际能力定标；
  - 高 SOC 功率校核与 BMS 退让升级为持久态带死区状态机，消除锯齿震荡；升功率平滑按时间（500 mA/s）归一；多约束统一独立算帽取 `min`，避免叠乘双重压流；
  - 修复预测式温控稳态 90s 后假死，升级 60s 窗口最小二乘（OLS）斜率。
- **充电头识别二期**：新增统一 `ChargerIdentity`（协议/功率/功率来源/证据/置信度/手动标记），PDO/APDO 推断功率只读展示并参与指纹；手动“识别不准”按去档位证据键保存，跨 `5V/9V/11V/20V` 切档不失效；修复 CMS 节点为 0 时把未知头误标 `cms/high` 的问题。
- **卡 5V 异常恢复与软重握手加固**：异常提示拆分 `stuck5v`（≥65W、<5.5V、<12W、30s）与 `slow`（45s），实时刷新功率并在重握手瞬态保留状态；修复软重握手将 0mV 掉电误判失败与 5V 线损误判成功的边界漏洞。
- **功耗、稳定与打包安全加固**：
  - 熄屏记住已验证背光节点（`bl.node`），消除整晚每 2 秒 fork `dumpsys power` 耗电；熄屏/满电待机自动放宽轮询间隔；
  - 修复系统直驱超时未确认时泄漏开关并阻塞看门狗问题（自动回滚 + 60s 冷却）；修复 iQOO 13 热区 IC 回退遇坏节点提前终止与冬季 `<5℃` 毫摄氏度漏判；
  - `FloatingHudService` 修复 Android 14+ 前台服务启动契约；移除残留 `POST_PROMOTED_NOTIFICATIONS` 权限；APK OTA 增加 `apkSha256` 校验；
  - `post-fs-data.sh` 去掉同步 `app_process64`；`customize.sh` 迁移默认对齐 `scene=intelligent` 并加换行保护；`user.zip` 与 APK 首装均自带 Ed25519 签名清单且规范化 `755/644` 权限。
- **真机与测试**：加入 X200s（V2458A）与 Neo12（V2618A）脱敏真实 fixture；Rust 单测 10+221 全部通过、`clippy -D warnings` 0 警告、`selftest` 404/404 通过、WebUI/status 契约与体积预算全绿。

## v2.7.0 · 移除原子岛、机型展示、充电头识别重做

> 本地构建与验证，**不上传 GitHub**；GitHub 仍为 v2.6.0。

- **彻底移除原子岛/实况胶囊**：删除模块 `island.rs`、`island_notify` 配置/状态/命令、`island_notify.dex`、App 的 Live Updates/ProgressStyle/授权与通知通道。保留普通状态栏通知（`live_notify`）、慢充告警、HUD 和插线顶部悬浮胶囊。
- **升级清理**：App 首次启动取消旧通知并删除 `cb_live_island` 通道与旧偏好；模块在 post-fs-data 调用旧 DEX 的 cancel 后删除旧 DEX/`island.*` 状态。旧 `island_notify=` 配置读取时忽略、保存时丢弃。
- **主界面机型**：status 新增 `device`（型号/市场名/品牌/平台/Android，按进程缓存，不读序列号），主界面显示 `vivo X300 Pro · V2502A` 一类的机型行；缺失时显示未知机型。
- **充电头识别**：不再因电压 ≥11V 猜 VFCP。按开源实现改为 `charge_protocol`/`vivo_flash_charge_type`/`chg_type` 等 vivo CMS 证据 > `usb_type`/PD PDO > 协商档位旁证；增加 PPS/UFCS/PD 识别；无证据但知道标称功率时显示“未识别协议 · 标称 XW”，而不是笼统未知；保留未知/低置信不套用偏好预设的保护，指纹加入 UFCS。
- **诊断包合一**：`diagpack`/反馈附件改为单个 `ChargeBoost-完整诊断-<型号>-<时间>.txt`，内容为反馈报告 + 脱敏诊断包 + 完整运行日志 + 最近跳电黑匣子；反馈页/日志页/实验室入口统一使用该文件；日志页按钮由 `exportlog` 改为 `diagpack`。
- **保留与修复**：保留前版本已修复的 SOC<5% 深度亏电预充保护；不新增直驱期间电池上限、不做体积压缩。
- **测试**：Rust 10+213；selftest 403；Android 29；Playwright 137/137（截图基线已更新）；status 契约通过；APK compile-check 通过。

## v2.6.0 · 优化与液态玻璃主题

- 直驱/识别：前台空结果保留最后有效值 + 窗口焦点兜底 + 2s 超时；support 进程级缓存、确认状态 3s 缓存、稳态快速路径；外部关闭直驱重试一次后失败关闭、清租约，不再假旁路。
- 全智能：BMS 回读退让、高 SOC 实测功率校核、升功率每轮 +1000mA 平滑；仅 all-smart 普通充电，不改 full/手动/直驱期间。
- 主界面：新增“输入功率 / 电池充电功率 / 电池 V/A”三列；HUD 两行显示。
- 性能：减少 root `getprop`/`settings get`；HUD 未充电 6s、充电 1.8s 轮询；空结果不重查；保留 `dumpsys` 超时。
- 液态玻璃：可选开关 + 透明/色调滑杆；`liquid.css` 卡片/导航/分段/弹层/按钮材质；旧“液态玻璃强度”改名“玻璃强度”；HUD 深色玻璃胶囊同步偏好；性能省电回退实色。
- 不做第 1 项（直驱期间模块级电池充电上限）；不做体积压缩；GitHub 发布 APK、用户模块与签名核心包，源码不上传。

## v2.5.4 · HUD 输入/充电/电池功率与日志核查（本地候选）

- Android 悬浮 HUD 充电时两行显示：输入功率（pw）、电池充电功率（bwp）、电池 V/A、SOC、温度、旁路标签；心跳日志增加 `充电{}W`。
- 日志核查：v2.5.3 在 03:32:38 打开系统直驱并保持，03:32:59 仍为输入 29W / 电池 5.79A（约 25W），说明原生直驱仅优先系统、并非停止电池充电；29.9W 是输入，不是电池充电功率。后续如要降低电池充电，需在直驱之上加模块级充电功率上限。
- 测试：cargo 10+210；selftest 412；Playwright 135；Android 29；APK 构建；不传 GitHub。

## v2.5.3 · 保持系统直驱（本地候选）

- 游戏加载时前台识别短暂丢失，不再立即退出 App 来源的系统直驱；`byp.hold` 仍在 90 秒内且系统直驱确认则保持，记录 `appbyp_hold`。真实退游/系统直驱关闭才恢复。
- 系统在旁路期间若关闭已打开的原生直驱，模块重新写入 `settings_battery_charge_director=1` 并等待设置+flag 确认，不再维持“旁路”假状态。
- 日志核查：v2.5.2 现场 03:09:23 开启 → 03:09:49 因识别丢失退出 → 03:09:51 电池 5.17A/30W → 03:10:24 重开。29.9W 为输入总功率；电池电流才是判断旁路的关键。
- Rust 10+210；selftest PASS=412；Playwright 135/135（UI 未改）；状态契约通过；真机自动续测待插电游戏前台确认。

## v2.5.2 · 模块自动开启系统直驱供电（本地候选）

> 本地构建/验证，**不上传 GitHub**；GitHub 仍为 v2.0.0。

- **用官方直驱设置而非裸节点**：系统直驱通过 `settings_battery_charge_director` 控制（参考 [QO 智能直驱](https://github.com/iQSOO/qo-direct-charge)）；全智能/`game`/`daily` 恢复 `app_game_mode=2` 游戏触发，模块检测到游戏时自动写入该设置为 1，等待设置和 `persist.vivo.game_bypass_charge_flag` 同步后让路。支持机型手动旁路同样优先 native；无 support 机型回退旧节点。
- **修复 35W 假旁路**：仅凭 `game_bypass_charge_flag` 不再让模块退出；必须系统直驱设置=1 且厂商 flag 同步。用户/系统中途关闭原生直驱时模块退出接管；模块自己从 0 开启的租约在退出/恢复时关闭，用户原本开启的不抢、不关。
- UI 全智能卡片改为“自动匹配电流，游戏自动开系统直驱”；保留满血一键入口。真机已手动验证 `settings_battery_charge_director=1` → `persist.vivo.game_bypass_charge_flag=1` 并可恢复 0；自动游戏触发+电池电流实际下降需插电游戏前台最终确认。
- 测试：Rust 10+210；selftest PASS=412；Playwright 135/135；Android 29；状态契约与体积见 `docs/ACCEPTANCE.md`。

## v2.5.1 · 系统直驱供电优先（本地候选）

> 本地构建/验证，**不上传 GitHub**；GitHub 仍为 v2.0.0。

- **游戏旁路交给系统直驱供电**：`intelligent`/`daily`/`game` 的 `app_game_mode` 默认从 2 改为 0；全智能仍识别前台游戏并执行 35% 降流/温控，但不再自动写 `game_bypass_charge_flag`。系统“设置 → 电池 → 电池健康与充电 → 直驱供电”或游戏魔盒打开直驱时，官方 `game_bypass` 变为 1，核心按既有原厂旁路让路逻辑暂停接管并还原节点；关闭时继续全智能降温。高级设置的“前台游戏自动旁路”（旧 `app_game_mode=2`）保留为手动选项，默认关。
- 新安装默认 `app_game_mode=0`（Config::defaults 与 shell 模板同步）；已有配置不强制迁移。全智能卡片文案改为“自动匹配电流，游戏降温；系统直驱”，旧“游戏自动旁路”简单模式不再作为默认。
- Rust 10+210；selftest PASS=412；Playwright 135/135；Android 29；状态契约通过；体积 10/10。真机/最终明细见 `docs/ACCEPTANCE.md`。

## v2.5.0 · 全智能算法与新手分层（本地候选）

> 本地构建/验证，**不上传 GitHub**；GitHub 仍为 v2.0.0。

- **全智能默认算法**：新增 `intelligent` 场景并由新安装默认使用。`smart` 温度自适应 + `pred_thermal` 温升预测 + board PI + App/game 检测 + BMS 回读共同决定 fcc；不是固定参数预设。`smart_soc_power_cap_mw` 在 SOC80→100% 给 20W→10W 线性电池功率帽（只降不升，实际仍受 BMS/CV）；全智能场景下检测到游戏时优先旁路，旁路不可用时按约 35%（最低 2500mA）限流并保留温控。传感器缺失/未知前台回退保守策略；硬保护/计划/SOC 上限优先。
- **满血快充与模式**：主界面 7 张卡（全智能/满血快充/均衡/冷静/夜间保养/极速 90%/原厂托管）。满血是显式用户选择，不受全智能场景层与线性帽影响，但硬温控/主板保护仍生效；界面明确引导“想要全程满血选满血快充”，并提示发热。旧 `game` 场景改为降温语义，不再满血。新增 `full/mid/cool/intelligent` 场景，模式切换会重置相关 SOC/应用/预测状态，防止夜间 80% 限制或自动层泄漏到其他模式。
- **高级设置分层**：设置新增高级模式开关（默认关）。关闭时底栏只有监控/曲线/设置，隐藏自动化/参数页、旧方案弹层的自动/手动/推荐标签，仅显示 7 个模式卡；打开后全部旧能力恢复（含手动预设/自动时段/推荐组合/参数/协议等），隐藏不丢配置。`cbctl` 不受影响。
- **默认/兼容**：`Config::defaults` 改为 `intelligent`（fcc=fcc_max、smart/app_auto/pred_thermal 默认开）；新安装 shell 模板同步；已有配置不强制迁移；`restore` 保持停用/stock，不误启用全智能。`app_game_mode=0` 现在可持久化，手动模式不再残留自动游戏策略。
- **旧版本与尾段**：V2307A 的 v1.48.4 stock/高温日志不作为 v2.4/v2.5 回归证据；X300 Pro v2.4 干净实测 80–90% 平均约 19W。不加强制尾段重握手或 BMS 绕过。
- 测试：Rust cb-core 10 + cbctl 210；selftest PASS=412 FAIL=0；Playwright 135/135；Android 29；状态契约通过；体积见 `docs/ACCEPTANCE.md`。

## v2.4.0 · 反馈修复与安全加固（本地候选）

> 仅本地构建/验证，**不上传 GitHub**；GitHub 仍为 v2.0.0。

- **x300p 80–90% 反复断充**：SOC≥80 同插头周期内，将 90W↔0W、9V→5V、USB 重分类视为涓流/重协商波动，不再像热换头一样反复交回系统；真实拔线/新插头仍正常处理。真实热换头加 90s 冷却；被忽略的 taper 计入稳定性与协议事件 `taper_suppressed`（60s 限频）。保留 v2.3 的 iQOO13 和满电脉冲保护。回放测试覆盖 82–84% 循环序列与真实换头。
- **主板硬保护不可关闭 + 用户可选板温档（v2.4.0 实测后 撤销强制 66/70℃ 上限）**：`hard_board = 生效门限 - 1.5℃`，不设额外全局强制上限；默认 `board_thr=0` 跟随原厂 DT（DT75℃→735=73.5℃，原厂/满血、不额外提前压温），用户可用现有配置选择 `board_thr=700`（685=68.5℃，均衡）或 `650`（635=63.5℃，冷静），无需新配置键/版本。即使 `temp_guard=0` 也生效并交回系统；`temp_guard` 只控制电池/IC 软保护。`status.bthr` 输出 effective、`status.hard_board` 输出硬门限；参数页/安全说明显示当前板温与硬上限并明确不可关闭。真机长充 69–72℃ 曾出现内核跳电风险，需要更保守时由用户主动选更冷档位。回放覆盖 V2405A 高温重启（83.1℃）与默认 73.5℃/68.5℃/63.5℃ 及回差场景。
- **充电头诚实识别 + PD 只读能力**：无协议证据时不再标成 STD，改 `UNKNOWN/未知充电器`，不自动套用偏好预设；`protocol.current.adp_inferred_w/adp_source` 仅在可靠 Fixed/PPS APDO 源能力时推断；不拿瞬时 adapter_power 当标称，**推断值只读、不参与控制/不提压**。协议医生增加能力区：适配器标称/推断、实际输入、模块限流/温控上限；未知时明确说明。
- **原子岛授权退避**：appops 失败后 30 分钟内不再每次刷新都重试，只记一次失败日志；`island preview` 可手动强制重试；`status.island_perm` 反映授权标记。反馈/设置给失败提示和重试入口。不新增权限。
- **稳定性计数与反馈改进**：sidecar/charge-report/health 顶层新增 `stability`：中断、真实热换头、被抑制 taper、最高板温、跳电风险；报告/健康展示。反馈页加版本闸门（非 v2.4.0 提示先更新，不阻断）、功能自检（期望/回读 fcc、实际功率、lim_who、run/guard）、具体功能/A-B 对比提示；旧核心字段缺失时隐藏。
- **测试**：Rust cb-core 8 + cbctl 200；后端 selftest PASS=398 FAIL=0（含 board_thr 0/700/650 用户档）；Playwright 122/122（原 106 + 新 16；含截图、axe、i18n、旧核心降级、主板策略选择）；Android 29（无原生改动，回归）；状态契约 98 顶层/5 个 v2 fixture 通过；新增 16 项 UI 测试与热换头/板温/PDO/授权退避/稳定性单元测试。体积见 `docs/ACCEPTANCE.md`。
- **范围说明**：不实现“自动用流量下载/隐藏流量”整活请求；不承诺 90W“顶满”、不绕过温控/OCP/内核；V2507A/ V2405A/ iQOO13 因无本机设备，以脱敏事件回放 + 用户 v2.4.0 复测验收；X300 Pro 真机长充待实际插线。
- **A/B 演练隔离**：v9.9.9 失败测试核心已移出 `ChargeBoost-v2.3.0/` 交付目录，单独放在 DSH-Go `ChargeBoost-A-B-drill-测试核心-勿在日用机安装/` 并加警示。


## v2.3.0 · 完整版：原生英文与语言同步（本地候选）

> 仅本地构建/真机验证，**不上传 GitHub**；GitHub 仍为 v2.0.0。

- **语言偏好**：WebUI 切换到 English 时同时写入本地语言状态，App 使用 `cb.lang` 偏好并在 App 内强制中/英显示；核心新增 `cbctl ui_lang [zh-CN|en]` 与 `data/ui.lang`（缺失/非法回退 zh-CN，非配置、不进快照/分享码）。同步在旧核心/命令失败时静默降级。
- **Android 原生英文**：新增 `values-en` 与 `AppLang`，覆盖小组件全部文案/按钮/内容描述、HUD 文本/无障碍/Toast/通知、磁贴、快捷方式（动态标签按偏好刷新；静态 launcher 标签按系统资源 locale）、加载/错误页、文件选择器、App 内提示/充电事件/语音、实况胶囊与 OTA 进度/错误；系统 locale 与 App 偏好隔离，默认仍中文。
- **核心用户可见文案英文化**：通知（实时功率、满电、SOC/计划、温度护栏、异常慢充、配件异常、插线模式等）、反馈/报告标题与关键标签、诊断导出标题/文件名、UI 现场节、CLI 顶层帮助与常用命令/参数错误；`headtest` 表头等。英文实时通知映射限流源英文标签，数值/单位正确。原始 `cb.log`/历史诊断正文保持中文并在英文报告标注 raw Chinese；`status` 诊断值/部分深层 JSON 错误/深层 OTA 错误等未翻译，清单见 `docs/UI_LANGUAGE.md`。
- **测试**：Rust 8 + 188；selftest PASS=356（含 ui_lang 读取/写入/非法回退/中文回归/caps native_en）；Playwright 106/106（含语言同步两种模式和旧核心 fallback，axe 零违规）；Android Robolectric 29 项（LanguagePreference 7 条 + 既有）；APK 编译/签名校验通过；`tools/android_ui_check.py` PASS；状态契约 96 顶层/14→15 caps + 真实 status 通过。体积见 ACCEPTANCE。
- **已知边界**：静态 launcher 短标签跟随系统 locale，不随 App 偏好重写；原始日志/历史正文中文；部分深层诊断/错误未英文化（清单见文档）；失败 A/B 回滚演练与真机全量复测已由 lead 完成（见 docs/ACCEPTANCE.md）；本地候选未上传 GitHub。


## v2.2.0 · 智控版：预测温控、应用预设与协议医生（本地候选）

> 仅本地构建/X300 Pro 验证，**不上传 GitHub**；GitHub 仍为 v2.0.0。

- **预测式温控**：新增 `pred_thermal`（默认关）。读取既有电池/IC/板温遥测，依据温升趋势与硬门限余量提前平滑压低 fcc（最多降至基线的 90/80/70/60/50%，下限 2A），只降不升、不修改任何阈值或护栏，数据不足/未充电/关闭时完全回退旧策略；`status.pred` 显示 enabled/active/reason；配置进快照，不进 CB2 分享码。
- **按应用充电预设**：`data/app_profiles.conf` 保存 `包名=预设`（仅 smart/full/mid/cool；`off` 删除）；`apps set-profile <pkg> <preset|off>`，`apps list` 保留 games/cool 并增加 `profiles` 对象。运行时仅在既有 app_auto/前台/充电/亮屏门控满足时，临时叠加 fcc/cc/smart/iin/vin/htccc_off；不改安全阈值、用户 SOC 上限、充电计划、旁路/温度/计划等配置，离开/拔线/关闭即恢复；与既有 game/cool 行为共存。`status.app_profile` 显示当前生效预设。
- **协议医生/时间线**：会话 sidecar 增量记录协议事件（插拔/协议/档位/vbus/chgv/adapter_power/重握手/热换头/限流），不增加采样频率；新命令 `cbctl protocol [--json]` 返回 current/events/notes/session（events 升序、上限 64、旧 sidecar 兼容）；WebUI“协议医生”显示当前协议与事件时间线，no_session/no_events/old_record/source_unavailable 等提示本地化。PD 解码仅在可稳定读取时输出 Fixed PDO（lab/medium 置信、校验范围），APDO/PPS 不猜；源不可用以 notes 说明。
- **测试**：Rust 8 + 183；selftest PASS=343；Playwright 104/104（axe 零违规、旧核心降级、新页面 1.4×）；状态契约 96 顶层字段/53 cfg/14 caps + 真实 status 通过；体积门禁/本地构建见 ACCEPTANCE。 
- **已知边界**：预测温控为可选实验，真机长充表现待观察；`protocol` 深层 PDO 仅可靠时解码；UI 事件 note 对部分新描述会按 raw 显示（旧核心/缺失说明不影响）；CI/未上传；失败回滚演练在 v2.3。


## v2.1.0 · 保养版：出发充电计划、健康档案与配件实验室（本地候选）

> 本版仅在本地构建并在 X300 Pro 真机验证，**暂不上传 GitHub / 不更新线上 update.json / 不创建 GitHub Release**；GitHub 最新公开版本仍为 v2.0.0。

- **出发感知充电计划**：设置/自动化页新增计划卡；可设开始窗口、保留电量（默认 80%）、出发时间、补满提前量、出发星期（位掩码）和“使用下一闹钟”。计划窗口内充到保留电量后停充保持，出发前自动恢复补满；拔线、关闭、高温/护栏、计划补满或无效/不支持时退出并保持原安全与充电行为。`status.plan` 提供状态、来源、时间与原因码；`cbctl plan` 只读，`cbctl plan alarm <epoch>` 供 App/自动化同步下一闹钟；配置键 `plan_enable/plan_hold/plan_lead/plan_start/plan_leave/plan_days/plan_alarm`，进快照/撤销、不进 CB2 分享码。无可用停充节点时显示不支持，不伪报。
- **Android 下一闹钟桥接**：`WebAppBridge.getNextAlarm()` 返回系统下一闹钟；广播接收器/启动刷新在获得 root 时把下一闹钟秒级时间写入 `/data/adb/chargeboost/plan.alarm`（失败退避/不阻塞）；核心在闹钟有效时优先使用，否则回退手动出发时间。无新危险权限。
- **电池健康长期档案 + 充电压力分**：新增 `data/health/history.jsonl`（版本化、365 天/2000 条压缩、原子写），只在插线/会话结束/每日最多一次采样，不提高轮询频率；`cbctl health [--json]`、`health clear`、`health_history` 开关。压力分 0–100 参考分（热暴露 0.35 / 高 SOC 0.25 / 吞吐 0.20 / 循环 0.20；温度暴露、SOC 阈值与置信度见 `docs/HEALTH.md`），缺数据降低置信度；WebUI 曲线页健康卡打开档案，展示趋势、分项与清理确认。
- **充电头/线材实验室与异常提醒**：`charge-report` 每组增加 `baseline`（有效会话≥3/≥5 给出中/高置信度）、`accessory_outliers`、顶层 `anomalies` 与新 finding 码（峰值下降/效率下降/温度上升/样本不足）；报告 sheet 显示基线区间、当前值与证据；`accessory_alert` 默认关，开启后仅在会话结束且置信度足够时通知一次，样本不足不通知。不做主动拉流测试，不推断充电头品牌。
- **运行时英文字典瘦身**：构建仍校验中英词典一致，但只内联英文运行时词典（中文直接用源文）；词典运行时约 191KB → 107KB，整份 HTML 780,688 → 762,689 B（含 v2.1 新 UI）。新增 UI 文案全部走 i18n。
- **测试**：Rust `cargo test --workspace` 7 + 155；`bash build.sh test` PASS=316；Playwright 94/94（18 张截图，axe 零违规，含计划/健康/配件/开关/旧核心降级/1.4×/英文）；Android NextAlarm Robolectric 11 项 + 既有 11 项通过；APK 编译检查通过；状态契约 fixtures+真实 v2 status 通过；体积 10/10 通过（详见 `docs/ACCEPTANCE.md` v2.1.0）。
- **已知边界**：计划 `complete` 为出发后至当天结束/下一窗口开始（较早者）；`plan_days` 可清空为 0（显示未选择出发日）；健康/配件数据仅本地；配件基线包含最新有效会话，阈值见 `docs/HEALTH.md`；后续 v2.3.0 已完成真机失败 OTA 回滚演练；本版未上传 GitHub。


## v2.0.0 · 自动规则/配置安全/报告/OTA A/B/双语与无障碍

这是 v1.50 之后的完整功能版本，`docs/IMPROVEMENTS.md` 的 P1–P3 12 项全部落地。未改充电策略与安全阈值，仅修正可证实的误归因并增加解释层。

### 自动规则与安全语言（P1 #1、P2 #7）
- `status` 新增 `rules` 固定优先级列表（19 条：enabled/boot/watchdog/soc_stop/gbyp/guard/full/bypass 及旁路源/softstart/precharge/temp/scene_auto/charger_pref），每项给出 `active / paused / overridden_by / src / since`；WebUI 自动化页可打开规则与安全说明，按优先级展示当前生效、被覆盖、等待与暂停状态。
- 仅 `sched / app / screen / scene_auto / charger_pref` 支持当前会话暂停（`rules pause|resume`）；拔线/关闭/恢复/撤销/启动会清除；暂停不写 config、不建快照、安全闸门永不可暂停。
- 修复 `soc_hold` 同时写 `guard.flag` 导致 SOC 上限被限流雷达误报为温度护栏；新增 `guard_reason`、`guard_since`、`guard_need`、`lim_id`、`phase`、`lim_since`、`soc_hold`、`pi_act`、`pi_cruise`；旧 `guard/lim_who/lim_tip` 保留兼容。
- 安全说明覆盖温度护栏（电池/IC/主板/传感器缺失）、温度阶梯、板温 PI/平滑、输入软护栏、低温保护、满电维护、SOC 上限、旁路、预充、CV 与自动场景；阈值取自运行时配置，只解释当前阶段和恢复条件，不伪造恢复时间。

### 配置快照、撤销与分享码 v2（P1 #2、#3）
- 统一配置提交路径：set/preset/scene/on/off/restore/导入以及看门狗自动切场景/充电头偏好都先存快照再写配置；3 秒内合并为一波，保留最近 5 个；`snapshot`/`snapshot restore`/`undo`；恢复禁用目标前先释放节点，失败不写配置；未知配置键保留。
- 分享码升级为 `CB2:`（schema v2，字段白名单+单位），严格拒绝未知键/不合法版本；越界钳制、非法时间忽略并给出差异；新增 `share export|inspect|import`，预览按应用/钳制/适配/忽略/未知分组。旧 `CB1:` 仍可导入，旧 `cfgexport/cfgimport` 保留兼容。
- WebUI 参数页提供快照卡、撤销条、快照列表与导入预览；所有恢复/导入后可再撤销。

### OTA A/B、签名清单与自动回滚（P1 #4）
- 上一份核心完整备份到 `data/core/prev`；热更前校验 tar/文件集/版本/`versionCode`/`module.prop` 与 **Ed25519 签名清单**（`bin/libexec/core-manifest` + `.sig`）；`ota core|core-local` 支持期望版本/code、拒绝降级与同版本（显式参数除外），保留旧 `OK <version>` 输出。
- 新核心启动后写 `boot.ok`；由上一版二进制执行独立守卫，启动失败/看门狗缺失/超时自动回滚并且只回滚一次；模块/standalone 使用 `/data/adb/service.d` 钩子；外部全量替换会使 pending 失效，防止误回滚。`ota status` 展示 A/B 槽位、状态与上次回滚；`ota rollback` 手动回滚。
- 发布脚本在签名私钥存在时生成签名核心包，并写入 `update.json` 的 `coreManifestSha256`/`minUpdaterCode`；CI 不签名发布。首次从旧版升级到首个 A/B 版本无自动回滚保护（已知迁移限制）。
- App 新增 `installOtaCoreEx`/`rollbackOtaCore`，回滚后重同步 webroot 并刷新；standalone stamp 跟踪 runtime 版本与清单，避免回滚后仍用旧界面缓存。`seal` 放行守卫与 OTA 回滚所需命令。

### 充电报告 2.0 与设备适配向导（P2 #5、#6）
- 会话新增 `data/reports/s_<end_ts>.json` sidecar（旧 `sessions.log` 不改）：机型/平台、策略、充电头标签/协议/协商档、线材指纹与置信度、能量、时间加权效率、峰值/3 点抗尖峰/300 秒持续、SOC 早后段、温度、限流事件、热换头分段；复用现有 tick 采样，不提高频率，活跃草稿每 30 秒落盘。
- `charge-report` 按机型×充电头×线材分组，给出发现码（头好线差、后段掉流及归因、原装头被系统限档、证据不足等）与证据数值；旧会话缺 sidecar 归“旧记录/未知”，不猜测。`charger kind <fp> <orig|third|none>` 由用户标注，未标注为 unknown，绝不自动宣称原装。
- `adapt` 只读返回 compat/原因码、DT/泵/节点可写性、充电头能力（不可读时明确要求不可读）与结构化建议/后续步骤；WebUI 设置页、方案页 DT 与首次推荐均可打开向导；建议只在确认后走正常 `set` 与快照，不执行 shell。

### 反馈闭环与隐私（P3 #12）
- 更新页展示当前/上一槽位、回滚入口、最近回滚结果与更新日志；回滚/升级进度可访问。 
- UI 记录最近 60 条稳定动作 ID/结果/耗时级别（输入值、包名、URL、剪贴板、账号、设备 ID、完整 UA 均不采集），预览中显示脱敏环境（屏幕/视口/DPR/方向/WebView 版本/语言/字号/主题/Tab/App 与核心版本）；可关闭附带记录并清除服务器端旧现场。`uitrace <base64>` 再次白名单校验并写入 `data/ui-trace.txt`，`feedback`/`report`/`diagpack` 附带“UI 现场”节。

### WebUI：英语、大字号与无障碍（P2 #8、#9）
- i18n：1569+ 可见文案（源文 key 方案，zh-CN/en 双词典内联单文件），`T()`/`@@one` 复数、占位符；默认中文、设置页可切 English（`cb.lang`，reload 生效）；设置 `<html lang>`、动态/画布/弹层/toast/aria 全走词典；后端原始日志/核心自由文本明确标注为中文原文。 
- 大字号：设置 1.0/1.2/1.4，`cb.textScale` 持久化；CSS 字号/控件/画布 rem 化，画布文字与布局随动，2.0 压力不崩；移除 viewport `maximum-scale=1` 允许用户缩放。
- 无障碍：所有开关/滑块/分段/可点击面补 role/aria/键盘可达；弹层统一焦点圈定、背景 inert、Escape/返回键关闭并归还焦点；toast/进度/加载有 live 状态；图表有可读摘要与 canvas 替代文本；修复浅色 token 对比度与按钮可访问名；axe 白名单清空并扩展到主要弹层；Android 原生 HUD/小组件最低透明度 70%、颜色与内容描述、大字号 Robolectric 测试（fontScale 1.0/1.5/2.0、180/250dp）。
- **体积重新定基**：由于 12 项功能与双语词典显著增加产物，v2.0.0 起预算上调为：`cbctl_arm64` 1,250,000 B、`html_raw` 850,000 B、`html_user` 630,000 B、`apk` 1,120,000 B、`core_tar` 1,100,000 B、`source_zip` 1,100,000 B、作者/用户模块 zip 1,100,000 / 1,120,000 B；赞赏码/背景图不变。模块 zip 仍不打包完整 CHANGELOG，源码 zip 保留 CHANGELOG。

### 工程与验证（P3 #10、#11）
- CI：新增 `check`（fmt/clippy/cargo test/selftest + 真实 status schema 契约）、`ui`（Playwright 1.66.1 + axe + 截图基线）、`android`（严格原生 UI 检查 + APK 编译检查）、`size`（完整构建/体积门禁）与夜间 Robolectric；terser 固定版本，缺 terser 直接失败；tag 只产 artifacts，不自动发不完整 Release。
- `tests/ui`：模拟 bridge，覆盖方案/全部设置/错误回滚/规则/快照/分享/报告/适配/OTA/反馈/返回键/焦点/英语/字号/布局；截图基线（360/412/横屏 × 浅/深色 + 英文/大字号/关键弹层）只在显式更新命令生成。
- `tests/schema` + `tests/fixtures/devices`：X300 Pro（合成 v2 基线）、iQOO 13（真实采集脱敏 + 合成 v2 补齐）、legacy v1.28.9、partial/unsupported、X200 Pro/s、X200 Ultra、Neo12 假节点 manifest；`status_contract.py` 校验 fixture、字段扫描与 selftest 导出的真实 v2 status；脱敏脚本保证节点只在 `/sys/`、无本机路径/长 ID。
- 结果（v2.0.0）：Rust `cargo test --workspace` 7 + 131 通过；selftest PASS=296；WebUI 78 项 Playwright 通过（含 16 张截图基线、axe 零违规、英语与 1.4× 字号）；`tools/android_ui_check.py --webui-strict` PASS；Android Robolectric 11 项通过；体积 10/10 通过重新定基预算（见 ACCEPTANCE）。

### 已知边界
- 英文覆盖 WebUI 界面；Rust 日志/诊断/核心输出保持中文并标注。 
- X200 Pro/s、X200 Ultra、Neo12 等 fixture 为按已知节点构造的 synthetic 假节点；iQOO 13 来自用户日志/诊断，当前控制机 X300 Pro 无法替代全部真机验证。 
- A/B 自动回滚自本版起才具备；首次从旧版升级无守卫。队列/守卫时序、真实 APK 更新与 service.d 启动顺序需真机继续验证。 
- 规则解释是只读解释，仍以 apply 的真实分支优先级为准；安全阈值未变。 
- 源码 zip 默认保留 CHANGELOG；模块 zip 不含完整 CHANGELOG（发布页/仓库可查）。



## v1.50.1 · iQOO 13（V2408A / sun）按日志适配
来自 iQOO 13（V2408A，骁龙，Android 17，DT 11500mA / 双泵）的日志与诊断包。
- **iin 无效节点**：该机 `/sys/class/power_supply/usb/input_current_limit` 可写但回读恒 0。此前会先刷“注入 iin 失败”，随后每次释放/离线都刷“还原: iin 写回失败（保留标记待重试）”，标记永远清不掉。现在首轮回读 0 即判定不可用，丢弃原值快照与写入标记，本次充电不再注入/还原；拔线/重启后重新探测。输入限流在该机型上暂时无法由模块调节。
- **热换头误判**：iQOO 13 在 18V 档会在 PD↔USB 之间重新分类；两端都仍在快充高压档时，不再把纯类型变化当热换头（VBUS 跌落、断电、adp 档位跳变检测保留）。同时模块自身 `reneg`/满电维护脉冲产生的 20 秒窗口及断充脉冲期间不再触发热换头，避免自触发释放节点、清空会话与重开软启动窗口。
- **未改的已知限制**：`cms_class/adapter_power_max` 缺失（`adp=0W`/“适配器功率不可读”，充电头指纹没有功率桶）；“IC 温度”实际回退自 `stm32_debug/bat_conn_temp`，智能档按既定温度系数降流（不放宽安全阈值）；20V/120W 由系统协商，模块只控电池侧 fcc。上述项需要真机补抓节点再评估。
- **测试**：Rust 7 + 85；selftest PASS=182（新增 4 项 iin 回读 0 回归，含 iQOO 13 场景）；构建与体积门禁通过。

---

## v1.50.0 · 混搭风 UI + 方案入口合并 + 逻辑/代码清理
- **混搭视觉**：纸感米白 + 墨色文字 + 赭金强调（浅色），石墨黑 + 暖白 + 琥珀/青绿（深色）；控制台式数据层级、纸感留白、减少重模糊和满屏大圆角。默认背景改为更克制的「奶油」，四个背景与三档质感保留。
- **统一方案入口**：监控页顶部新增「运行方案」底部弹层，把原「新手 10 秒 / 充电模式 / 经典快捷场景」三套入口合并为：自动时段（日常/游戏/夜间/极速 + 自动切换）、手动档位（智能/满血/均衡/冷静/原厂托管）、首次推荐组合。重复的“原厂”场景移除。
- **术语与逻辑**：`原厂托管`（preset stock，交回控制但保留模块）与 `恢复原厂并停用`（restore，清空配置并停用）分开；移除主操作栏「应用」（`set` 已即时生效），维护动作移入设置 → 维护与故障处理；自动时段开启时手动档位会显示覆盖提示并可一键关闭；显示/通知类开关统一归入设置，策略页只保留保护与自动化；电池温度阈值/温度保护、内核观测查看/停止等重名与重复按钮清理。
- **前端结构**：新增 `spec.js`（选项/文案唯一来源）、`actions.js`（串行动作队列 + pending + 统一反馈）、`controls.js`（声明式分段/滑杆绑定）、`scheme.js`（方案弹层）；`ui-build.js` 移除重复的预设/场景构建逻辑；`startup.js` 拆分为页面/功能模块；CSS 改为 tokens/base/components/pages/themes/responsive 分层，移除旧覆盖层。
- **原生表面**：Java 壳、错误/启动页、小组件、HUD 同步新配色；热更守护修复：旧 `_boot` 退出时只清理自己的 pid/lock；核心热更前扫描并停止模块内全部旧 `_boot`（避免残留守护抢锁）；Rust 测试 7 + 84。
- **未改变**：充电策略、安全阈值、配置键、CLI 语义、JSON 字段与 bridge 契约不变；所有旧功能在新位置可达。
- **测试**：Rust workspace 7 + 84、`bash build.sh test`（PASS=178）、WebUI 静态检查、`tools/ui_smoke.cjs` mock 浏览器冒烟、APK 签名与体积预算通过。
- **体积**：保持预算内（HTML/用户压缩版、模块/APK/核心/源码包详见 `tools/size_report.py` 输出）。

---

## v1.49.0 · 模块重构 + 奶蛙 UI 2.0 + 体积优化
- **Rust 核心重构（行为等价）**：`cbctl` 拆为 `extras/`（应用/通知/诊断/分享/体检/媒体/OTA/热更）、`control/`（策略/pulse/旁路/重握手/apply/scene）、`watchdog/`（锁/热管理/分段 tick/开机）；`run_loop` 拆成采样→策略/Apply→通知/会话→降额/恢复→睡眠阶段，执行顺序与错误路径保持原样；`main.rs` 命令分发不动。Rust 测试 7 + 82 项通过，clippy 0 告警。
- **Java App 重构**：`MainActivity` 的 `NativeBridge` 抽为独立 `WebAppBridge`，`RootShell.grantOverlay` 收拢 5 处 `appops` 覆盖层授权；包名、Manifest 组件、JS bridge 方法名、Intent action/extra 与文件路径均未改。
- **WebUI 源文件化**：源文件迁入 `webui/`（CSS token/组件/主题/页面 + 按功能拆分的 JS）；`tools/build_webui.py` 按固定顺序拼回单个自包含 `module/webroot/index.html`；`tools/check_webui.py` 检查 ID 引用、SVG 图标、桥接钩子与内联 JS 语法；仍不加载外部资源。用户版继续走 terser。
- **奶蛙 UI 2.0**：顶栏改为「状态徽标 + 44dp 图标操作」，桌面大屏/日夜图标化；底栏换 SVG 图标并保留五页签；卡片标题、长说明、主卡四项指标、字号/间距/对比度统一；新增 design token 与刷新层；小屏避免标题竖排与数值折行；弹窗/按钮圆角与触控区统一；支持 `prefers-reduced-motion` 与 `:focus-visible`。
- **原生表面统一**：小组件、悬浮 HUD、启动页、错误页与 App 壳统一金/墨/米白配色；错误页支持深色主题；新增 `colors.xml` 资源。
- **修复**：OTA 结果页 `syncOtaChanUi` 作用域错误；曲线页「电池健康」极值渲染的 `a is not defined`；支持作者卡片不再请求不存在的 `support_alipay_qr.png`；`module/webroot/index.html` 改为由 `webui/` 源文件生成，不再手工维护。
- **体积**：赞赏码 170,996 → 5,997 B（2 色索引 PNG 逐像素等价）；背景图 221,378 → 102,254 B（WebP 缩小）；未压缩 HTML 306,316 → 298,092 B，用户压缩版 212,564 → 210,314 B；aarch64 `cbctl` 使用 lld ICF，848,808 → 841,752 B；作者版/用户版模块 zip、APK、核心热更包、完整源码包全部通过 `tools/size_report.py` 预算。源码归档不再重复打包生成的 `module/webroot/index.html`（保留 `webui/` 源文件与生成工具）。
- **测试**：Rust workspace 7 + 82 项、`bash build.sh test`（PASS=178 FAIL=0）、WebUI 静态检查、APK v3 签名验证通过。

---

## v1.48.13 · vivo/iQOO 机型表扩充
- 安装页机型表补充：X300 Pro 卫星版（V2502DA）、X200 Ultra（V2454A/V2454DA）、iQOO Z9 Turbo+（V2417A）、Z10 Turbo（V2452A）、Z10 Turbo+（V2507A）、iQOO 11（V2243A）、11S（V2304A）、11 Pro（V2254A）、X90（V2241A）、X90 Pro+（V2227A）、vivo S18（V2323A）、S19（V2364A）。
- **所有未收录的 vivo/iQOO 机型**：读取 `ro.product.marketname` 显示真实机型名，规格显示“以节点探测为准”，不再直接报“未收录机型”；适配结论仍由 `fchg_fcc_ma`/DT 上限/电荷泵运行时决定。
- README 规格表同步补全，并注明 200W 机型（iQOO 11S/11 Pro）超出当前 120W 设计，按节点探测。
- V2454DA 板温/单电芯适配继续包含。

---

## v1.48.12 · 单/双电芯判定修正
- `batcheck` 旧逻辑只要 `bat_type==2` 或同时读到 `cell1_voltage`/`cell2_voltage` 就判「双电芯 2S」，会把部分单电芯机（V2454DA）误报。
- 新逻辑优先看电池总压：2.0–5.5V 判单电芯 1S，6.5–10.0V 判串联双电芯 2S；总压不可用时才回退 `bat_type`/双 cell 节点。
- 单电芯时隐藏 C2 与“双电芯压差”文案，不再因无效 `cell2` 节点误显示。
- 新增 `dual_cell_prefers_battery_voltage` 回归测试。

---

## v1.48.11 · HUD 防最近任务强停 + V2454DA 适配
- 定位到 HUD 消失时系统退出信息为 `reason=USER REQUESTED / subreason=FORCE STOP / single-cleaner`：vivo 最近任务划掉会直接强制停止整个 App，前台服务也挡不住。
- 主界面改为 `excludeFromRecents=true`，并在启动时调用 `setExcludeFromRecents(true)`；HUD 不再出现在最近任务里，从根上避免被一键清理划掉。
- 需要返回 App 时点 HUD 前台通知或桌面图标；关闭 HUD 用双击悬浮窗/卡片开关。
- HUD 卡片文案补充说明。
- **V2454DA（X200 Ultra）适配**：安装页机型映射加入 `V2454DA*`；板温探测避开 `stm32_debug/bat_temp` 在 V2454DA 上停在 15.5℃的假值，改为在 `stm32/bat_temp`、`cms/primary_board_temp`、`cms/parallel_board_temp` 等候选里选与电池/壳温合理的节点（V2454DA 会落到真实约 32℃的 `parallel_board_temp`）。Rust 测试增至 81 项。

---

## v1.48.10 · HUD 预览入口 + 文案消歧
- HUD 卡片新增「预览/隐藏」按钮，直接切换 `FloatingHudService`，方便验证划掉后台是否保活；卡片文案注明 App 胶囊不是系统原子岛，并提示原子岛开关在「策略」页。
- 原子岛预览继续走 `cbctl island preview` 真实 dex 路径。

---

## v1.48.9 · 原子岛预览走真实推送路径
- 新增 `cbctl island preview`：用独立 tag/id 通过与正式充电相同的 `island_notify.dex` 走系统原子岛，7 秒后自动撤销，不再用假的顶部悬浮胶囊冒充。
- WebUI「原子岛预览」优先执行该命令；仅当命令不可用时才退回 App 原生实况预览/悬浮胶囊。
- 预览使用独立 tag，不会覆盖正式充电胶囊，也不会写入正式原子岛节流状态。

---

## v1.48.8 · 撤销通知同步开关偏好
- 撤销 App 原生实况通知时附带 `island_notify=false`，App 写入本地 `island_notify_allowed`；关闭原子岛/总开关后，即使后续点通知栏按钮或小组件动作也不会再重新弹岛。
- WebUI 关闭「原子岛实时功率胶囊」且「状态栏常驻」也关闭时，走带偏好撤销广播；若常驻仍开着，则立即切成普通通知通道。

---

## v1.48.7 · 总开关关闭/恢复原厂通知收口
- WebUI 关闭「总开关」、执行 `off`/`restore`、看门狗看到模块 disable 标记时，除撤销模块原子岛通知外，同步广播 `ACTION_LIVE_CANCEL` 撤销 App 原生实况/常驻通知，避免“模块关了还挂岛”。
- 原有「原子岛实时功率胶囊」开关关闭时仍走立即撤销/切换普通通知通道逻辑。

---

## v1.48.6 · 原子岛关闭彻底收口
- **立即撤销**：在 WebUI 关闭「原子岛实时功率胶囊」时，模块除撤销自己的 `android/vivo_hp_live` 通知外，立即广播让 App 撤掉原生实况通知；若同时开了「状态栏常驻实时功率」，则立即切成普通通知通道。
- **按钮动作也遵循开关**：App 收到的 `island_notify` 会写入本地；通知栏/小组件点「切满血/旁路」等触发的实况刷新不再绕过模块原子岛开关重新弹岛。
- **开关记忆**：`island_notify_allowed` 本地偏好随模块广播同步，避免旧通知残留。

---

## v1.48.5 · 原子岛开关联动 + 预览修正
- **App 原生实况通知跟随原子岛开关**：模块广播 `ACTION_LIVE_UPDATE` 时附带 `island_notify`；关闭模块「原子岛实时功率胶囊」后，模块通知与 App 原生 Android 16/17 实况胶囊都会停止，不再出现“关了模块开关 App 还弹岛”。
- **预览改为真原子岛**：App 设置里的预览按钮现在优先调用系统实况通知（`showIslandHandshake`），无权限/不支持时才退回顶部悬浮胶囊；按钮改名「原子岛预览」。原「插线灵动胶囊握手弹窗」改名「插线顶部悬浮胶囊（独立悬浮窗）」，并注明不是系统原子岛，避免与模块开关混淆。
- **HUD 任务移除加固**：`FloatingHudService.onTaskRemoved` 重新确认前台状态，服务继续存活；任务划掉不再带走 HUD。
- 日志/反馈诊断继续保留 v1.48.3/v1.48.4 的原子岛 state/dex/screen 与热压制落盘信息。

---

## v1.48.4 · 悬浮窗常驻 + 原子岛诊断

- **悬浮窗后台划掉不再消失**：`FloatingHudService` 改为前台服务（low-importance 静音常驻通知），Manifest 增加 `stopWithTask=false`、`foregroundServiceType=specialUse` 及对应权限/属性；任务从最近任务划掉后服务继续运行，START_STICKY 支持进程被回收后重建。
- **原子岛诊断**：报告新增 `dex=yes/no`、`screen=on/off/unknown`；缺少 `island_notify.dex`、亮屏检测不可用、`POST_PROMOTED_NOTIFICATIONS` 授权失败、`app_process` 启动失败都会写限频日志，便于判断为什么没上岛。
- **亮屏兜底增强**：`dumpsys` 优先走绝对路径，兼容 `mWakefulness=Awake`、`Display Power: state=ON`、`mInteractive=true` 输出。

---

## v1.48.3 · 日志与反馈诊断增强

- **反馈报告**：新增管理器/内核版本；新增安全开关（`therm_unlock`、`board_thr`、`pi_ctrl`、`watchdog`、`screen_smart`、`thermal_prof`、`island_notify`）、热压制 active/温区原值记录/旧标记状态、原子岛状态；日志尾部从 60 行提升到 120 行。
- **日志导出**：`exportlog` 的摘要同样带安全/热压制/原子岛诊断；WebUI 运行日志从最近 100 行扩到 200 行。
- **诊断包**：`export_diagpack` 增加 `SAFETY_DIAG` 段，最近日志从 40 行提升到 120 行。
- **崩溃现场保留**：壳温压制启用/开始还原/逐温区还原/完成等关键日志改为 `log_sync` 立即落盘，减少临时 Root 下死机重启后关键日志丢失的概率。

---

## v1.48.2 · 原子岛亮屏检测 + 壳温压制临时 Root 收尾

- **原子岛亮屏检测对齐参考模块**：不再读到第一个背光节点 0 就判息屏；遍历 `/sys/class/backlight/*/brightness`、`/sys/class/lcm/*/bl_level`、`/sys/class/leds/lcd-backlight/brightness` 等节点，任一 >0 即亮屏，全 0 时用 `dumpsys power` 的 `mWakefulness=Awake` 兜底（2 秒缓存）；无法确认亮屏时不推送。未充电/看门狗离线分支会撤销残留胶囊。
- **壳温压制彻底不触碰 /proc/PEM**：移除旧版 `therm.pem` 自动写回 `/proc/pem/thml_key_type` 的逻辑，只清理旧记录并写日志；卸载脚本同步删除 `/proc` 兜底写入。升级自 v1.46.7 时不会再触碰 PEM 节点。
- **壳温压制写入串行化**：`thermal_unlock::sync/restore` 与 `release_to_system` 统一获取跨进程 `ApplyLock`，拿不到锁时保留标记待重试；删除 main 中绕过写锁的重复 `restore` 调用；关闭/恢复过程保留逐温区日志，便于定位临时 Root 死机发生在哪一步；冻结时跳过不可写 `emul_temp`。
- **安装完成页重写**：成功页精简为设备/系统、适配结果、充电规格、可写上限、使用提醒、卸载与反馈；部分适配或不适配时才输出关键诊断节点，不再刷完整节点清单；直驱旁路探测移除旧的 `disable_charge` 候选。
- **测试**：Rust workspace 79 项、假节点自检 178 项通过。

---

## v1.48.1 · 底层安全修复 + 热更/APK 收尾

- **彻底移除危险协议调试口写入**：`debug_chg_protocol_exit` 不再被探测、缓存、清零或卸载触碰；旧断充脉冲残留不会再让普通 `set`/恢复/重握手路径写这个内部调试节点，统一只操作官方 `disable_charge`。
- **互斥锁竞争失败不再无锁继续**：`ApplyLock` 等待超时后返回未获取状态，`apply_once` / `release_all` 立即中止本轮写 sysfs，避免与后台看门狗并发写节点；失败时命令会明确报错并保留现有状态等待重试。
- **壳温压制恢复真实原值**：开启前记录各 `thermal_zone*/emul_temp` 的原值，关闭/拔线/超温/满电/SOC<5% 预充/关闭看门狗等所有返回路径统一还原，不再固定写 0；旧版 `therm.zones` 无原值的记录仍兼容。
- **节点语义收紧**：旁路只认真实旁路控制节点，不再回退写 `disable_charge`/`input_suspend`；`htccc_off` 只操作 `htccc_enable`；运行期 FCC 不再误用 `constant_charge_current_max` 额度节点；控制节点优先选择可写项；板温回退移除 PA/电池热敏等易误判温区。
- **温度遥测保护**：`battery/temp` 与 IC/板温使用同一有效性过滤；温度节点全部不可读时，温度保护开启的情况下跳过注入并交回系统。
- **UEPP 覆盖层备份**：投放前备份同名原有 XML，关闭/卸载时还原；若用户在模块开启期间自行修改过覆盖层则不覆盖用户内容。
- **热更核心包补全**：`ChargeBoost-v<ver>-core.tar.gz` 现在携带并更新 `island_notify.dex`；解包前校验白名单条目/拒绝路径穿越与符号链接，逐文件原子替换；APK 单机模式云更后会同步刷新 App 本地 WebUI。
- **原子岛权限与失败恢复**：`appops` 授予实况通知权限失败时不再写入成功标记，后续刷新会重试；核心热替换中途失败会清理暂存并尝试拉起现有守护，避免留下无守护状态。
- **独立 APK 修复**：APK 每次构建强制重新生成用户版运行时并打入 `island_notify.dex`；模块启用检测统一检查 `disable/remove`；前端命令超时与原生执行超时对齐；`xtask version` 同步更新 `AndroidManifest.xml` 版本号。
- **看门狗生命周期**：`wd_start`/`run_loop` 尊重模块 `disable/remove` 标记；锁目录先写 PID 再原子 rename，避免并发启动双看门狗；修复锁目录含 PID 时 `wd_stop` 无法清理的问题。
- **测试**：Rust workspace 78 项、假节点自检 176 项通过（含新增的危险节点、原值还原、节点语义回归）。

---

## v1.48.0 · 移植原子岛实时充电胶囊

- 新增 `island_notify` 开关（默认开）与 `island_notify.dex`（移植自 vivo/iQOO 天玑充电温控 v4.5.8）：
  充电时通过 `app_process64` 向 OriginOS 原子岛/超级通知推送实时胶囊（`⚡52W` 胶囊 + 功率/电流/板温 + 协议/电芯温度/电量），旁路直驱时显示蓝色「⚡旁路」胶囊。
- 行为对齐参考实现：首次推送自动授予 `POST_PROMOTED_NOTIFICATIONS`；亮屏刷新、息屏暂停；功率变化 ≥2W / 板温 ≥1℃ / 电量变化或满 15 秒才刷新；拔线、关闭开关、关闭模块、停止看门狗、卸载时自动撤销。
- 安装/热同步会携带 `island_notify.dex` 并设为 444；旧配置自动补 `island_notify=1`。

---

## v1.47.1 · 刷入即重启 / 动开关死机重启修复

- **刷入热生效不再误杀进程**：`customize.sh` 停旧守护前校验 `/proc/<pid>/cmdline` 必须属于 `cbctl _boot` / `service.sh`，避免跨重启 PID 复用杀到系统进程导致刷入即重启；`MODPATH` 尾斜杠归一化，避免热同步自毁。
- **默认不再自动切场景**：默认配置新增 `scene=daily`、`scene_auto=0`（含旧配置迁移），核心 `Config::defaults` 的 `scene_auto` 改为 0；修复夜间自动切到 night 档把 `fcc` 压到 4000 并覆盖用户参数。
- **关闭亮屏解锁正确还原**：`restore_scene_dis` 不再因接管前原值为 1 而跳过写回，改为按接管前原值还原（原厂 1）；升级后首次 apply 会把旧版遗留的 `scene_disable=0` 兜底恢复为 1。
- **壳温压制不再写 `/proc/pem/thml_key_type=0`**：移除 PEM 写 0 与 chmod 644，仅兼容还原旧版 `therm.pem` 记录的原值；移除 `cfg.fcc >= 1000` 生效门槛；新手「亮屏满血」不再自动开启 `therm_unlock`。
- **UEPP 不再杀 `com.vivo.pem`**：开关仅投放/回收覆盖层，重启 PEM 或手机后生效；卸载脚本同步移除 kill 与 `/proc` chmod。
- **其它**：官方 `game_bypass_charge_flag` 优先于 `charge_bypass`；卸载兜底归零三个旁路节点并收紧进程匹配；模块「执行」按钮 `fcc` 取顶部实时值而非 `cfg.fcc`。

---

## v1.46.7 · 移除 KHS 内核插件 + 板温门限回归原厂墙 + 安装/卸载收尾

- **彻底移除 KHS 内核插件（`vfcs_thr.ko`）**：旧版 `post-fs-data.sh` 会在 `khs_enable=1` 且内核指纹匹配时，用 tmpfs + bind mount 把 `vfcs_thr.ko` 挂进 `/vendor_dlkm/lib/modules` 并调 `write_khs` 热改内核温控门限。现全部删除，同时移除 WebUI「开机 KHS 内核门限插件」开关和「板温硬门限同步」档位（自动 / 75 / 78 / 80 / 85℃），模块不再触碰任何内核模块或挂载。
- **板温门限强制不超原厂**：`effective_board_thr_dc()` 改为取「DT 探测值（默认 75℃）」与用户设定值的较小者，超原厂墙自动钳到 75℃，避免把门限拉到 85℃ 撞穿内核硬保护；selftest 改为断言「board_thr 超原厂墙自动钳制 750」。
- **安装/卸载补全 `boot.lock` 清理**：`customize.sh` 热生效流程与 `uninstall.sh` 停守护时补上 `boot.lock/pid` 并删除 `boot.lock` 目录；卸载 PEM 清理改为只写 `thml_key_type`、不强制 chmod，进程用 `kill` 而非 `kill -9`。
- **新增 3 项回归**：Neo12 `chgv=3` 底噪滤除并回退 vbus 识 9V 档、SOC<5% 深度亏电预充雷达识别、半导体制冷背夹（板温 7.8℃ < 电芯 10.5℃）豁免 12℃ 低温限流。

---

## v1.46.6 · 壳温压制安全模式 + 免重启热生效 + 开机零阻塞

- **壳温压制改「安全模式」**：仅冻结纯 vivo 虚拟壳温区（`tz_shell*` / `shell_*` / `vir_shell*` / `skin_*`），严格排除 MTK `vtskin*` / `lvts` 及所有真实硬件 NTC/芯片温区；不再 `chmod 444 /proc/pem/thml_key_type`、不再截断覆写 `/dev/thermal/thermal_data_summary.conf`、不再 stop/start `thermal_core` / `thermald`，避免天玑 MT6991 与临时 Root 越狱模式触发内核温控看门狗重启。旧版遗留的 `therm.svcs` 会在升级后自动拉起并清理。
- **开机服务彻底解耦**：`service.sh` 不再前台 while 等待和 15 秒守护，改为调用原生静态二进制 `cbctl boot` 以 setsid + 关闭全部继承 FD 脱离拉起，本体 <10ms 返回，避免占住 `late_start` 管道阻塞后续模块。
- **`post-fs-data.sh` 极速放行**：配置已就绪时直接退出，不再启动 cbctl 解密/封条校验。
- **安装支持免重启即时热生效**：`BOOTMODE=true` 且 `sys.boot_completed=1` 时，停旧守护/看门狗、把 `modules_update` 暂存区同步到 live 目录、拉起新版看门狗，临时 Root / 软重启无需冷重启；`customize.sh` 去掉 `exit 0`，避免被管理器 source 执行时提前终止收尾流程。
- **卸载补齐后台守护**：按 `boot.pid` / `svc.pid` 校验 cmdline 后结束进程并清标记。
- 反馈邮箱追加官方 QQ 群 `1140695505`。

---

## v1.47.0 · 正式版 / CI 内测双通道 + 一键云更核心（免重启 3 秒热更）

- **新增「正式版 / CI 内测」双更新通道**：设置页 →「在线更新 (OTA)」支持一键切换正式版（`update.json`）与 CI 内测版（`update-ci.json`），尝鲜修 Bug 与稳定使用两不误。
- **新增「一键云更核心（`cbctl ota core`）」**：每次发布同步生成约 1MB 的闭源核心包 `ChargeBoost-v<ver>-core.tar.gz`（含 `cbctl` + `scripts/*.enc` + `webroot` + `module.prop`），内置纯 Rust + Java 双重 SHA-256 校验，模块版与独立单 APK 均可一键下载、原子热替换并自动重启看门狗、刷新页面——**免重刷模块、免重装 APK、临时 Root 不掉权**。

---

## v1.46.7 · 全面适配临时 Root / 越狱模式 + 零 KO 零分区加固 + 底层大重构

- **彻底移除 KO / KHS 插件与高门限跳电陷阱**：
  - 全仓清除 `vfcs_thr.ko` / `write_khs` / `kthr` / `khs_enable` 相关代码与界面项；`post-fs-data.sh` 精简为纯配置初始化（实测 `<22ms` 极速放行），**0 系统/厂商分区写入、0 挂载、0 KO**，完美兼容锁 BL 临时 Root（越狱模式）。
  - 移除策略页中 KO 时代遗留的「板温硬门限同步（78℃/80℃/85℃）」按钮，后端自动将生效板温门限严格钳制在原厂 Devicetree 硬门限（`75.0℃`）以内，彻底根治无 KO 时残留高门限配置导致撞墙跳电的问题。
- **修复天玑 MT6991（X200s 等）与临时 Root 动开关死机重启**：
  - `壳温/PEM 限流压制` 重构为**纯安全模式**：不再 `stop/start thermal_core/thermald`，不再 `chmod 444 /proc/pem/thml_key_type`，不再覆写 `/dev/thermal/thermal_data_summary.conf`，仅冻结纯 vivo 虚拟壳温区（`tz_shell*` / `vir_shell*`），严禁碰联发科 `vtskin*`。
  - 彻底禁用危险调试口 `vfcs_class/debug_chg_protocol_exit`，`重新协商` 统一走官方安全 `cms_class/disable_charge` 脉冲；`UEPP` 与卸载脚本改用温和 `SIGTERM` 重启 PEM。
- **模块 ZIP 支持「免重启 / 软重启即时热生效」**：
  - 修复 `customize.sh` 末尾 `exit 0` 提前中断安装器的问题；正常开机态刷入模块 ZIP 自动热同步运行文件到 `/data/adb/modules/chargeboost` 并以脱离进程秒拉看门狗，**临时 Root 刷完无需冷重启（软重启也不掉进程）**；同时保留 `modules_update` 不影响永久 Root 冷重启。
  - 独立单 APK 的 `service.d` 钩子同步升级为原生 `cbctl boot`（`<30ms`），`RootShell` 补齐极简临时 Root 环境的标准 `PATH`。
- **高通（iQOO Neo12 等）适配与底层性能优化**：
  - 修复高通 `chgv=3` 底噪击穿 `stm32_debug/vbus` 回退的问题（有效电压门槛提至 `>=2500mV`），`proto_detect` / 热换头 / 换档瞬态 `gvjump` 全部统一走 `eff_v`；修复插线握手 `fast_ready` 判定并缩短慢握手等待；旁路节点优先挑选首个可写安全节点。
  - **零子进程内核环缓冲读取**：用 Linux 原生 `klogctl` 系统调用替代每分钟 16 次 `fork/exec dmesg`，高功率满血期跳过雷达投票扫描，熄屏放宽快照频率；黑匣子升级为尾行签名追踪（环缓冲回绕不漏抓），并忽略 `fchg_disable=0` 清除投票与重握手后 20 秒窗口。
  - **智能识别半导体制冷背夹**：板温比电芯低 `≥2.5℃` 或中途降温 `≥4℃` 时自动豁免 `5～12℃` 冬季低温防析锂限流（保留 `<5℃` 凝露极寒兜底）。
  - 修复 `SOC < 5%` 亏电预充阶段误报「异常慢充预警」；修复过温熔断/停充期间通知栏与温度曲线冻住；`_boot` 二层守护新增原子 `boot.lock` 防双实例抢拉；`apply_once / release_all` 新增内核级 `flock` 跨进程互斥锁；旁路保活改为脏值跳过零重复写入。

---

## v1.46.5 · 紧急修复部分机型刷入重启卡开机（彻底解耦启动脚本）

- **彻底解耦 `service.sh` 杜绝阻塞开机 / 阻塞后续模块**：旧版 `service.sh` 在前台直接执行 `while` 等待与 15 秒死循环守护且未关闭标准输入输出管道，在部分 Magisk / KernelSU / SukiSU / APatch 管理器上会占住 `late_start` 管道或卡住排在后面的模块直到超时（最长可达 5–10 分钟）。现已将守护逻辑彻底放入后台脱离子进程并关闭全部标准流（`</dev/null >/dev/null 2>&1 &`），`service.sh` 本体在 **10 毫秒内立即 `exit 0`**，同步加入 `svc.pid` 单实例防重复拉起。
- **`post-fs-data.sh` 极速明文直出（<2ms，零二进制启动）**：用户版不再在同步卡开机的 `post-fs-data` 阶段拉起 `cbctl` 解密与封条校验；未开启 KHS 插件时 1ms 直接放行，开启 KHS 时也增加 `timeout 8` 防卡死。
- **Devicetree 节点探测去重提速**：`/sys/firmware/devicetree/base` 存在时不再重复遍历 `/proc/device-tree` 软链，缩短首次启动探测耗时。

---

## v1.46.4 · 精简独立 App 设置页（移除 OriginOS 隐藏实况授权入口）

- **移除无开关的「去授权」入口**：由于 OriginOS 7 系统隐藏了第三方实况通知开关，移除设置页中会引导至空设置页的「接入系统实况胶囊 / 原子岛 + 去授权」选项，保留纯粹轻量的「插线灵动胶囊握手弹窗」+「极客悬浮 HUD」+「通知栏/锁屏 Android 16+ 双段进度条实况卡片」。

---

## v1.46.3 · 全栈审计收尾（卸载脚本彻底清除 debug_force_bypass + 旁路广播状态同步修复）

- **卸载与安装脚本彻底去危**：移除 `uninstall.sh` 中残留的 `debug_force_bypass` 写入，新增卸载时自动还原 `cms_class/game_bypass_charge_flag=0`；同步更新 `customize.sh` 安装自检探测官方安全直驱旁路节点。
- **修复广播状态文件名笔误（`ubyp.flag` → `byp.hold`）**：修复夜间定时、单次临充、前台游戏与亮屏触发旁路时，向独立 App 推送的 `ACTION_LIVE_UPDATE` 误报 `bypass=false` 的问题，原子岛实况胶囊、桌面小组件与轻语音播报现可实时精准识别所有旁路场景。

---

## v1.46.2 · 热换头保护 + 壳温压制精准收口（防非原装换原装头死机重启）

- **新增「热换头保护」状态机（[watchdog.rs]）**：检测非原装头 ↔ 原装快充头快速热插拔（如 `adpm` 0W→90W、协议/USB 类型突变或 `chgv` 跌落），即使未捕获完整 `on=0` 离线周期，也立即交回全部节点、清空旧头会话并强制重启握手避让窗口，杜绝在原装头 VFCP 协议握手瞬间强行注入高流冲突。
- **壳温压制温区精准收口（[thermal_unlock.rs]）**：移除过宽的 `*ntc*` / `*wifi*` 匹配规则（旧版在天玑 MT6991 上会误冻 `ap_ntc`/`soc_ntc`/`ltepa_ntc`/`usb_ntc` 等 31 个硬件温区），现仅冻结纯虚拟壳温/表皮模型（`tz_shell` / `tz_game_shell` / `skin` / `vir_*`），大幅提升换头与亮屏温控稳定性。
- **拔线还原防干扰 + 日志净化**：驱动拔线已将 `fchg_fcc_ma` 归零时不再离线强写 `fcc_max`；修复无高压加速时重复刷屏「高压加速: 已停止并还原」；过滤反馈 TXT 中 `cable_matched` 残留控制字符/NUL 字节。

---

## v1.46.1 · 紧急修复 vivo X200s 等天玑机型开启旁路直供死机重启

- **根除旁路死机重启元凶（`vfcs_class/debug_force_bypass`）**：
  - 经 `vivo X200s (V2458A / MT6991)` 反馈日志与内核符号定位，旧版将 `/sys/class/vfcs_class/debug_force_bypass` 作为首选旁路节点；该节点实为 `vfcs_core` 电荷泵 1:1 直通工程调试口，在非 VFCP 或 9V 充电状态下写入 `1` 会直接触发内核恐慌 / PMIC 复位导致死机重启。
  - **彻底移除 `debug_force_bypass` 写入逻辑**（含主动旁路、电量稳压、夜间定时、前台游戏旁路、满电维护与旧版残留 `byp.orig` 清理），全系切换为 OriginOS 官方安全直驱节点 `cms_class/game_bypass_charge_flag`（次选 `charge_bypass` / `straight_charge_enable` / `cms_class/disable_charge`）。
- **精确区分本模块主动旁路与系统游戏魔盒旁路**：避免本模块写入 `game_bypass_charge_flag=1` 后误判为外部游戏旁路而无法正常退出，雷达与状态徽标显示同步修正。

---

## v1.46.0 · Android 16/17 官方实况胶囊 / 原子岛接入（Live Updates + ProgressStyle）

- **接入 Android 16/17 官方实况通知通道（`POST_PROMOTED_NOTIFICATIONS`）**：
  - 独立 App 正式支持 OriginOS 6/7（Android 16/17）系统级实况胶囊 / 原子岛通道，免 LSPosed、免系统框架 Hook。
  - 插线握手与充电全程自动发送 `EXTRA_REQUEST_PROMOTED_ONGOING` + 短文本关键芯片（`86W` / `旁路80%` / `VFCP`）+ `Notification.ProgressStyle` 双段渐变电量进度条（0–80% 快充金 / 80–100% 恒压青），支持顶部状态栏胶囊与锁屏实况展示，附带「一键满血 / 旁路直供」快捷操作按钮，拔线自动消散。
- **双轨智能降级与一键授权入口**：
  - 设置 → 独立 App 原生体验新增「接入系统实况胶囊 / 原子岛」开关与「去授权」直达按钮（自动跳系统实况通知设置页，返回 App 即时刷新授权状态）。
  - Android 15（OriginOS 5）及以下机型或未开启系统实况授权时，自动无缝回退至液态玻璃悬浮灵动胶囊。

---

## v1.45.1 · 紧急修复底部导航栏消失

- **修复浅色主题底栏不显示**：修复 `v1.45.0` CSS 选择器误把 `.tabbar` 一起隐藏的问题，5 个底部导航键（监控 / 曲线 / 策略 / 调校 / 设置）恢复正常悬浮显示，同步修复夜间模式底部操作栏背景样式。
- **标题单行精修**：收短「自动化联动」折叠卡标题，窄屏下保持单行清爽对齐。

---

## v1.45.0 · 信息架构全面统一与视觉大瘦身（五页重构 / 开关分层 / 零混乱操作栏）

- **告别零散编号，五页职责彻底对齐**：移除历史遗留的「一、开关 / 二、重新协商 / 三、参数 / 四、充电节点 / 五、运行日志 / 六、诊断」杂乱序号；底栏第四页升级为「调校」，五页分工清晰明了：**监控（日常看与切） · 曲线（数据与体检） · 策略（自动化与温控） · 调校（底层参数/重握手/分享码/节点） · 设置（外观/App体验/OTA/工具）**。
- **顶部极简收口 + 首页去冗余**：把顶部 5 个主题壁纸按钮收回「设置 → 外观与主题」，顶栏只保留「🖥️ 桌面大屏」「🌙 夜间 / ☀️ 浅色 一键切换」与状态徽标；首页移走与「充电模式」打架的旧版「场景」卡（折入策略页底部），把高频的「单次临时补电（80/85/90/95%）」提上首页，打开即用。
- **核心/进阶开关分层**：策略页 15 个平铺开关拆分为 **7 个日常核心开关** + **默认折叠的 8 个进阶底层开关**；「夜间定时护电池」「前台 App 感知联动」「经典快捷场景」统一折叠并在标题栏实时显示生效状态。
- **归档与设置大幅减负**：曲线页把「充电头指纹」「🏆 充电战绩殿堂（展开自动重绘图表）」「跳电黑匣子」改为默认折叠抽屉；设置页精简为「外观与主题 / 独立 App 原生体验（HUD 样式子折叠）/ 在线更新」+ 4 项折叠工具箱，「运行日志」不再默认展开占满屏幕。
- **智能底栏显隐**：底部「恢复原厂 / 重启看门狗 / 应用」操作条仅在「监控 / 策略 / 调校」三页出现，曲线分析页与即时生效的设置页不再被多余按钮干扰。

---

## v1.44.0 · 成品级体验全套打磨（液态玻璃弹窗 / 深浅自定义壁纸 / 浮窗自动显隐 / 线性马达震感 / 新手 10 秒向导）

- **自定义壁纸深浅玻璃切换 + 蒙版浓度滑块**：设置页支持一键切换「浅色玻璃 / 深色烟熏」卡片风格，并开放 `0%–65%` 蒙版透明度滑块，亮图暗图、二次元与夜景壁纸均能通透高级呈现。
- **全站 5 处输入框升级为液态玻璃统一弹窗**：导入配置分享码、充电头改名、历史曲线备注、前台 App 名单添加全部告别老旧系统灰弹窗，自动适配深浅色与原生返回键关闭。
- **悬浮功率 HUD「仅充电时自动显示」**：新增开关，开启后插线自动弹出悬浮胶囊、拔线自动隐藏不占桌面。
- **线性马达触感反馈（独立 App 专属）**：切 Tab、点预设、拨开关与确认弹窗自动触发清脆微震动（`CLOCK_TICK` / `CONTEXT_CLICK`），并在设置页提供独立开关。
- **首次打开「新手 10 秒向导」卡片**：为新机友提供「🟢 日常稳妥 / 🔥 亮屏满血 / 🎮 边充边玩」三套一键起步方案，点完或点「收起」即永久隐藏。
- **细节收口**：统一清除海报旧版号兜底，精修 `module.prop` 模块简介并附上官方 QQ 交流群 `1140695505`。

---

## v1.43.5 · 新增官方 QQ 交流群（1140695505）一键加群入口

- **底部反馈栏与 FAQ 新增 QQ 交流群入口**：支持一键复制群号 `1140695505` 并直接唤起手机 QQ 跳转加群资料卡，方便机友交流调校分享码与新机型适配。

---

## v1.43.4 · 全量底层 + App 深度体检与 7 项细节 Bug 根治（`clippy` 零告警）

- **修复原厂托管模式日志误报「BMS 限流」刷屏**：`cbctl _loop` 此前未校验 `cfg.fcc >= 10000`，导致切原厂（`fcc=0`）时也会被出厂节点 `fcc=15600` 触发误报；现仅在模块实际接管大电流且非旁路/非满电时记录。
- **修复「原厂预设 / 恢复原厂 / 关闭总开关」残留与缓存延迟**：
  - `preset stock` 与 `restore` 同步清空单次临时补电目标（`once.soc`）、完整还原壳温/PEM 压制与 UEPP 覆盖层，并立即失效 `cbst` 缓存实现 WebUI 秒刷；
  - `on` / `preset` 注入前补齐电流符号校准，状态上报 `tgt` 同步纳入低温防析锂柔充上限。
- **修复独立 App 后台线程池泄漏**：`PlugIsland`、`FloatingHudService`、`ShortcutActivity` 全部改为复用单例工作线程池，杜绝每次插线/切换浮窗/点快捷菜单残留空闲线程。
- **增强自定义壁纸文件管理器兼容**：除系统相册 MediaStore ID 外，同步兼容文件管理器 `document/primary:...` 路径直读；顶部 5 背景按钮栏支持窄屏平滑横滑防溢出。
- **Rust 全工作区 `cargo clippy --all-targets` 零告警**。

---

## v1.43.3 · 彻底解决 Android 17 / OriginOS 相册 `ENOENT` 读取失败 + 顶栏新增「自定义」背景快捷按钮

- **修复 OriginOS Android 17 选图报 `open failed: ENOENT`**：系统相册选择器返回的虚拟 `content://media/picker/...` 句柄在 FUSE 层报错时，自动通过 Root 查询真实 MediaStore 路径安全复制到应用私有缓存并完成 EXIF 方向校正与高清压缩，100% 读取成功。
- **顶部背景栏「夜路」旁新增「自定义」按钮**：支持与奶蛙 / 受难 / 奶油 / 夜路一键自由互切（切回内置主题不删已存自定义壁纸）；尚未设图时点「自定义」直接拉起相册选图。

---

## v1.43.2 · 根治自定义壁纸选图无回调问题（`singleTop` + Android 13–17 系统相册选择器）

- **根治自定义背景壁纸选图后不生效**：
  - 定位到独立 App 原 `MainActivity` 声明为 `launchMode="singleTask"`，导致 Android 在调起系统相册 `startActivityForResult` 时直接取消回调、无法回传所选图片；现已改为 `launchMode="singleTop"`。
  - Android 13–17 优先直调系统官方 Photo Picker（`ACTION_PICK_IMAGES`），绕过第三方相册跨任务中转；WebView 关闭本地缓存（`LOAD_NO_CACHE`）并在 `onResume` 补推壁纸刷新，确保选图瞬间 100% 生效并永久保存。

---

## v1.43.1 · 修复自定义背景壁纸不生效 + 折叠「前台 App 感知联动」卡片

- **彻底修复自定义背景壁纸不生效**：
  - 独立 App 改为原生相册选择器 + 本地文件持久化（`custom_bg.jpg` 由内置本地服务直出），自动校正手机拍照 EXIF 旋转方向、无 `localStorage` 容量上限、重启 App 永久保留且选图后立即弹窗生效；
  - KsuWebUI / WebUI X 端移除 `display:none` 触发限制并新增多档自动压缩兜底（1080 → 760 → 540px），降低遮罩透明度让自定义壁纸在液态玻璃后清晰透出。
- **「前台 App 感知联动」卡片支持折叠**：策略页中「前台 App 感知联动」改为默认折叠状态，标题栏实时展示开关/联动状态，点一下即可展开管理游戏与相机/导航名单，策略页更清爽。

---

## v1.43.0 · 阶段快充 PK + 冬季防析锂柔充 + 异常慢充告警 + 充电头一键命名 + Tasker 自动化接口

- **阶段快充计时器 & 横向 PK（`20→80%` / `10→90%` / `10→50%` 自动打点）**：后端归档与曲线页自动计算各里程碑段耗时与均功；设定任意记录为对比基线后，在同电量重叠区间直接输出「快了 X 分 Y 秒 🏆」横向 PK 战绩，并同步印入充电战绩海报图。
- **冬季低温防析锂柔充保护**：实测电芯温度低于 12℃ 自动分档柔充预热（`<12℃` 55%、`<10℃` 35%、`<5℃` 20%），防止低温大电流引发硅碳负极析锂伤电芯，并在首页限流雷达实时提示，回暖至 12℃ 自动恢复满血。
- **异常慢充 / 卡 5V 主动预警（带一键重握手）**：接入 65W+ 快充头且低电量凉爽状态却连续 45 秒卡在 `<18W`（常见于线松或卡 5V 握手）时，自动弹出提醒通知并附带 **「一键重握手」** 快捷按钮。
- **充电头一键快捷命名 & 场景绑定（含自动旁路）**：监控页接入充电头后直接展示快捷命名条，一键命名（如「床头90W」「车载快充」并持久保留不被覆盖）+ 绑定专属自动策略，新增 **「直接旁路」** 绑定选项。
- **Tasker / MacroDroid / Scene 自动化联动接口**：独立 App 开放 5 组标准广播 Intent（切预设 / 控旁路 / 设单次临充 / 开关悬浮 HUD / 强制重握手），设置页内置一键复制模板，轻松实现连车载蓝牙切冷静、连公司 Wi-Fi 设临充 85% 等极客玩法。

---

## v1.42.0 · 6 大深度差异化功能全落地（vivo 原厂电芯体检 / AMOLED 桌面充电大屏 / HUD 进阶 / 跨机型配置分享码 / 单次临充目标 / 无线快充线圈观测）

- **vivo 原厂电芯深度体检报告（`cbctl batcheck`）**：曲线页一键直读 vivo 原厂 `si_battery_support` 硅碳负极标志、DCR / EIS 电芯内阻（mΩ）、原厂 SOH 健康度、真实循环次数、校准 vs 设计容量与单/双电芯压差，自动评出 S / A / B / C 级健康报告。
- **AMOLED 桌面充电大屏仪表盘**：监控页顶部一键进入纯黑（`#000000`）防烧屏床头/桌面充电大屏——巨幅实时瓦数 + SVG 电量环 + 实时时钟 + 电芯/主板/线圈温度，每 45 秒像素微漂移防烧屏，独立 App 内自动常亮，双击或按返回键退出。
- **悬浮功率 HUD 进阶版**：支持 **极简纯数字（如 `76.8W`）↔ 完整极客模式** 单击无缝切换（双击关闭、长按切满血/旁路），并开放 **45–100% 透明度滑块** 与 **小 / 标准 / 大三档字号** 实时微调。
- **跨机型安全配置分享码（`cbctl cfgexport` / `cfgimport`）**：一键生成紧凑 `CB1:...` 分享码；导入到不同 vivo / iQOO 机型时，电流自动按本机 DT 上限等比缩放并安全钳制，发群/发酷安直接复刻。
- **单次临时补电目标（`cbctl oncesoc`）**：策略页顶部一键设定本次临时充至 80% / 85% / 90% / 95% 自动切旁路停充，不改全局配置，拔线瞬间自动清空恢复原策略。
- **无线快充专项识别 & 无线线圈温控观测**：读取 `wireless/online`、`wlc_therm` 线圈温度与 `wls_vivo_current`，首页状态徽章/大屏自动识别无线快充并展示线圈温度，线圈 ≥ 46℃ 实时入雷达告警。

---

## v1.41.0 · 单 APK 独立运行 + 7 大高阶花活全落地（悬浮 HUD / 灵动胶囊 / 头线阻体检 / 长按快捷 / 战绩殿堂 / 语音播报 / 一键 OTA）

- **单 APK 独立免模块运行（约 920 KB）**：APK 内置闭源封条版 Rust `cbctl` 核心与混淆液态玻璃界面，未刷模块的手机安装单个 APK 并授予 Root 即用（自带系统级 `service.d` 开机守护）；已刷模块时自动无缝直连模块。
- **桌面悬浮实时功率胶囊（极客 HUD + 专属下拉磁贴）**：支持自由拖动贴边吸附、双击隐藏、长按循环切「满血 / 旁路 / 原厂」，熄屏自动零轮询省电，并新增下拉控制中心「功率浮窗」磁贴。
- **插线「灵动胶囊」握手弹窗**：插上充电线顶部滑出 3.5 秒液态玻璃胶囊，展示握手协议与实时爬坡功率，不抢占触摸。
- **充电头 / 数据线体检打假（`cbctl cablecheck`）**：读取真实硬件线阻 `cable_mohm`（mΩ）+ 电荷泵转换效率（%）+ 输入/热损，直接给出 S / A / B / C 评级与诊断建议。
- **桌面长按图标「4 键快捷菜单」（App Shortcuts）**：长按桌面图标直达「一键满血」「旁路直供」「悬浮功率窗」「一键反馈」。
- **App 内一键原地无感 OTA 升级**：检测到新版 `apkUrl` 时带进度条拉取（支持国内 GitHub 镜像回退）并走 Root `pm install -r` 原地升级。
- **充电战绩殿堂 & 轻语音播报**：曲线页新增历史最高峰值勋章、累计快充电量与趋势柱图；支持满电 / 旁路 / 过温 / 拔线汇总轻语音播报（静音/震动模式自动不打扰）。

---

## v1.40.0 · 独立 App 原生常驻通知/小组件联动 + 常驻 Root 通道 + 满电日志瘦身 + 安全提醒与 FAQ

- **独立 App 全面原生化（ChargeBoost.apk v1.40.0）**：
  - **常驻 Root 长连接通道**：单条交互式 `su` 会话替代高频 fork，WebUI 轮询与滑块操作延迟大幅下降、后台更省电。
  - **原生静音常驻功率通知**：自动接管状态栏实时功率显示（专属闪电图标、`IMPORTANCE_LOW` 静音不弹横幅、充电期防误滑、点通知直达 App），通知栏直接内置 **「一键满血/切回原厂」** 与 **「旁路直供」** 快捷按钮；拔线汇总 2 分钟自动收起；未装 App 时仍自动回退 `uid=2000` 系统通知。
  - **桌面小组件实时刷新 + 快捷切换胶囊**：亮屏充电时由看门狗每 12 秒轻量推送刷新（熄屏零唤醒、零额外 `su` 开销），底部新增 **「⚡满血」** 与 **「旁路」** 一键胶囊按钮。
  - **原生返回键手势 + 深色主题防闪白**：返回键依次关闭全屏曲线/统计弹窗 → 回到监控首页 → 再次按才退出；持久化「夜路」深色底色消除冷启动白屏闪烁；版本号与 `module.prop` 自动联动同步。
- **模块引擎与 WebUI 优化**：
  - **满电 `100%` 待机日志瘦身**：`SOC=100%` 且功率 ≤3W 时心跳记录自动从 60 秒放宽至 20 分钟，避免 0W 刷屏顶掉真实快充日志。
  - **高温控线安全提醒横幅**：当 `temp_stop ≥ 50℃` 或 `board_thr ≥ 80℃` 时柔和提醒配合散热背夹使用。
  - **内置常见问题（FAQ）卡片**：设置页内置 4 条高频答疑（亮屏满血 / 70% 恒压降流 / 防跳电推荐 / 一键反馈）。

---

## v1.39.5 · 修复状态栏常驻实时功率通知（Android 14–17）+ 精简「一键反馈」

- **修复状态栏常驻功率通知失效**：Android 14–17 禁止 root (`uid=0`) 直接调用 `cmd notification post`（此前会报 `Caller root:0 trying to post for invalid pkg root` 导致无通知）；现统一切换为 `uid=2000 (com.android.shell)` 身份发通知，并在开启开关瞬间弹出确认通知、已安装独立 App 时点击通知直达控制台。
- **精简「一键反馈」**：底部反馈区收敛为单个 **「一键反馈」** 按钮，点击直接生成反馈 TXT 文件并调起系统分享/邮件附件发送。

---

## v1.39.4 · 修复黑匣子 OCP 误报刷屏 + 板温骤升阻尼防跳电 + 发送默认 TXT 附件

- **修复黑匣子假 OCP 误报**：排除 vivo 驱动每秒打印的正常配置心跳 `[FCHG_IC] ibus_ocp_thr_ma=4500`，不再每 30 秒刷屏误报并顶掉真实跳电取证；同步修复 `exportlog` 读取 `trips/` 子目录黑匣子文件。
- **PI 板温控流骤升阻尼**：主板短时急剧升温（预测温升 ≥2.0℃）时自动放宽前馈至 3.0℃ 并加大单步收流幅度，提前刹车防止撞穿内核板温硬门限跳电归零。
- **反馈默认发送 TXT 附件**：点击「发送 TXT 文件」直接生成 `.txt` 到下载目录并通过 Android `MediaStore` 授权调起分享/邮件附件发送。

---

## v1.39.3 · 运行日志/反馈一键导出文件 + 恒压 (CV) 雷达识别

- **日志与反馈一键落盘文件**：在「五、运行日志」新增 **「导出日志文件」**（`cbctl exportlog`，含设备摘要、最近最多 800 行 `cb.log` 及最近 3 份黑匣子取证），在底部反馈区新增 **「导出反馈文件」**（`cbctl exportreport`），直接保存 `.txt` 到手机「下载」目录（`0644` 权限），免复制粘贴即可直接发送。
- **恒压 (CV) 自然降流雷达提示**：当电量 ≥65% 且电芯电压触达满压平台（如单电芯 ≥4.50V / 双串联 ≥8.96V）导致电流自然衰减时，首页限流归因雷达明确提示「恒压 (CV) 自然降流」，直观区分物理恒压与温控/驱动限流。

---

## v1.39.2 · 80W+ 满血放行 + 高通 SM8850 (Neo12) 深度适配 + 在线 OTA + 闭源用户版加固

- **80W+ 满血窗口优化**：输入过流软护栏（`ibus_guard`）上限由 78% 调优至 90%（背夹激进 93%）；修复闭环 PI 控温降温回升偏慢问题；屏蔽本模块主动控温引发的掉档误降流；默认 IC 温度保护线调整为 `75℃` 贴合原厂余量。
- **高通 SM8850 / iQOO Neo12 深度适配**：扩展设备树电流上限与出厂 `fchg_fcc_ma` 识别（解锁 17.6A 双泵）；优先识别高通原厂 `primary_board_temp` 板温；补齐 `stm32_debug/ibus`、`battery/chg_voltage`、`usb/usb_type` 方括号协议与 `qcom-battery/restrict_chg` 雷达监测。
- **全能增强（v1.38–v1.39）**：首页实时「限流归因雷达」、闭环 PI 贴墙控温、纯用户态壳温/PEM 限流压制（拔线 100% 还原）、`fuelsummary/user_custom` 接入、单电芯 1S 防误重握、黑匣子心跳误报修复、常驻实时功率通知栏、前台 App 感知联动、夜间定时预约充满、一键生成充电战绩海报图、脱敏适配诊断包、在线 OTA 检查与用户版 WebUI 全自动混淆封条。

---

## v1.37.0 · 主动旁路供电 + 亮灭屏分档 + 温控预设 + 充电头指纹 + 实验室上屏 + 拆图瘦身

- **主动旁路供电与自定义电量稳压（`bypass_mode` / `bypass_soc`）**：策略页新增「关闭 / 强制旁路 / 电量稳压」三档，支持 40–98% 自由设线与 5% 回差恢复，自动保存并在退出/拔线时精确还原节点原值；兼容 vivo `debug_force_bypass` 与高通 `input_suspend` / `disable_charge`。
- **亮灭屏智能分档（`screen_smart`）**：零外部进程读取背光亮灭屏状态，支持「亮屏温柔·熄屏满血」与「亮屏旁路·熄屏满血」两档自适应，边玩不烫、锁屏恢复满速。
- **温控降流阶梯预设（`thermal_prof`）**：支持「护电池温和（-2.5℃）/ 平衡默认 / 背夹激进（+2.0℃）」三档，同时联动电芯温度与主板温度近门限平滑曲线。
- **充电头指纹识别与偏好自动匹配（`cbctl chargers` / `charger pref`）**：按协议与标称功率自动建档记录各充电头次数、峰值功率与平均转换效率，支持为每个充电头绑定专属预设（插上自动切一次）。
- **历史曲线增强（备注 / 单条删除 / 任意叠图对比）**：`sessions.log` 向下兼容扩展备注字段，回放顶栏支持一键备注、单条删除以及把任意历史充电记录设为对比灰基线。
- **实验室诊断上屏**：设置页新增「实验室诊断工具」折叠卡，一键调用内置只读 `i2cdump`（快充 IC 寄存器）、`kdiag`（内核充电驱动观测）与 `headtest`（换头对比）。
- **液态玻璃三档强度 + 自定义壁纸 + WebP 拆图瘦身**：将 3 张内嵌 base64 背景拆为独立 `bg_*.webp` 文件按需加载（`index.html` 体积锐减 295KB），设置页支持「高透 / 标准 / 性能省电（关模糊）」三档液态玻璃与本地相册自定义壁纸。
- **高通平台板温补全 + 系统通知提醒（`notify`）**：无 `stm32_debug/bat_temp` 时自动探测 `thermal_zone` 的 `chg-therm / skin-therm / quiet-therm`（毫度自动归一）；可选开启系统通知（充满 / 停充 / 温度护栏 / 捕获内核跳电，180 秒限频防刷屏）。

---

## v1.36.2 · 全站液态玻璃（Liquid Glass）视觉升级

- **全主题液态玻璃卡片**：浅色三背景（奶蛙 / 受难 / 奶油）由纯白实底升级为半透明液态磨砂玻璃（`blur(16px) saturate(165%)` + 135° 斜向镜面曲率微光 + 菲涅尔顶脊高光），并适度降低底图白雾遮罩让背景光晕自然透出；夜路背景升级为深烟熏液态玻璃（`blur(18px)`），兼顾通透层次与文字/图表锐利度，五线曲线卡单独匹配深海青脊折射玻璃。
- **悬浮液态胶囊底栏**：底部 5 标签导航升级为高饱和磨砂液态胶囊（`blur(22–24px) saturate(185%)`），选中项新增弹性液态高亮胶囊背板与微缩放压感反馈。
- **指尖折射光斑与控件统一**：优化按住卡片时跟随手指的折射光晕（消除旧版死白过曝糊字问题）并加入轻压缩放反馈；底部操作条、Toast、历史胶囊条、极值卡与背景切换按钮全面统一液态玻璃顶脊高光语言。

---

## v1.36.1 · 独立「曲线」一级标签页 + 五线双轴大图 + 历史胶囊回放条 + 时间滑块

- **底部导航新增独立「曲线」页**（`监控 | 曲线 | 策略 | 参数 | 设置`），主卡片统计条点击直接跳转；经典三图/录制视图仍可从曲线页底部一键打开。
- **五线双轴超级图表**：单图同步叠加 功率 W（左轴 + 面积渐变发光）、电流 A、电芯 °C（虚线）、真实板温 °C（发光）、电量 % 与板温硬门限红虚线，5 枚图例支持点击独立开关，支持峰值功率醒目徽标、顶部悬浮气泡总览与灰色基线对比。
- **横向历史会话胶囊条 + 回放顶栏**：顶部一键横滑切换「实时」与各次历史充电归档（`MM-DD HH:MM (soc0→soc1%)`），进入回放后展示回放提示条与「返回实时」按钮。
- **双向联动时间轴滑块 + 单点详情卡**：支持在画布上直接按住左右拖动或拖动底部时间轴滑块，同步刷新选中时刻的功率 / 电流 mA / 电量 / 电芯温度 / 真实板温 / 历时与全程极值。
- **后端 7 列曲线采样与一键清空**：`curve.csv` 及归档曲线升级为 7 列（新增电池电流 mA 与真实板温，完全向下兼容旧 5 列记录），新增 `cbctl sessions clear` 命令支持二次确认清空历史归档与曲线；同时修复切换背景主题时 `bg-night` 残留导致的画布配色不刷新问题。

---

## v1.36.0 · 电池健康双口径 + 历史曲线回放 + 充满 ETA + 黑匣子取证 + UEPP/IBUS 护栏

- **双口径电池健康度（`cbctl health` + 统计页卡片）**：同时展示 vivo 官方 UI 健康度（`persist.vivo.ui_battery_capacity_value`）、系统 SOH、循环次数、设计/满充容量，以及基于历史大跨度充电会话（中位数 ±25% 去离群 + ΔSOC 加权）反推的实测容量与健康度。
- **多会话自动归档与历史曲线回放（`cbctl sessions` / `session`）**：每次完整拔线自动归档至 `sessions.log` 与 `curves/`（滚动保留最近 15 次），统计页支持点击任意历史充电记录加载回放并一键切回实时。
- **剩余充满时间预估 ETA**：主卡片实时显示预计充满耗时（按实时电流 + 10 段 CV 衰减模型估算，不依赖虚标的 `time_to_full_now`）。
- **跳电黑匣子自动取证（`cbctl trips` / `trip`）**：内存环形缓冲保留 2 分钟逐秒指标，捕获内核真跳电 `dmesg` 后自动落盘事发前 30 秒 + 后 30 秒取证报告与初步研判，同步附入反馈报告与统计页查看。
- **输入电流防 OCP 软护栏（`ibus_guard`）**：自动读 DT `vivo,ibus-ocp-thr-ma` × 电荷泵数计算安全软上限，超线前柔顺压流防 VFCP 硬复位。
- **边充边玩净放电记账保护**：按本机电流符号自动标定方向，高负载边充边掉电时标记 `netdis=true`、不把净放电误算为充入 mAh/充电功率。
- **可选 UEPP 解除高温暂停后台同步（`uepp_unrestrict`，默认关）**：纯 `/data/bbkcore/pem/uepp/unified/` 覆盖层，带严格结构 diff 安全闸，关闭或卸载精确回收。

---

## v1.35.0 · 稳健护栏加固 + 板温平滑闭环 + WebUI 曲线升级

综合实机排障与多方案对比，在不破坏跨机型通用性与零分区污染前提下完成一轮全面增强：

- **防 OriginOS 熄屏墓碑冻结**：`cbctl` 看门狗启动及每 30 秒巡检（以及 `service.sh`）自动将后台守护进程迁出 App `uid_*` cgroup 至根 cgroup，避免通过管理器 WebUI 拉起看门狗后熄屏被冻结。
- **原厂游戏旁路供电联动让路**：探测 `cms_class/game_bypass_charge_flag`，检测到开启旁路供电时自动暂停注入并还原 `fcc` / `htccc` / `scene_disable`，退出后自动恢复；WebUI 顶栏同步显示「旁路供电」。
- **第三方伪造电芯温度告警**：探测 `cms_class/fixed_temp`，非 0 时在日志与 WebUI 顶栏显式告警，防止 45℃ 电芯温控护栏失明。
- **`htccc_off` 充电期护栏加固**：严格限定仅在充电期且 `SOC < 99%`、未超温、未开游戏旁路时生效，拔线 / 满电 / 超温 / 旁路立即按首次快照还原。
- **亮屏场景限流解锁（可选、动态显隐）**：自动探测 `cms_class/scene_disable`，仅支持的固件在 WebUI 露出「解锁亮屏限流」开关，严格按反极性（写 0 解除、写 1 恢复）安全读写与还原。
- **主板温度采集与近门限提前平滑压流**：自动探测 `stm32_debug/bat_temp` 与 DT `vivo,temp-exception-thr[0]`，结合 6 秒升温斜率预测在距硬门限 5℃ 内平滑压流、距硬门限 1.5℃ 熔断交还，减少撞 75℃ 内核板温墙跳电；状态 JSON 与 WebUI 同步展示板温与硬门限。
- **WebUI 曲线升级**：主卡片与统计页曲线全面升级为二次贝塞尔平滑 + 渐变面积填充 + 微发光 + 峰值标注气泡 + 温度保护红虚线参考线，保留拖动不碰 DOM 的高帧率优化。

---

## v1.34.1 · 修复还原刷屏（Neo12 实测反馈）

来自 iQOO Neo12（V2618A）100W 头实测：峰值 73W，高通适配生效；
但日志暴露一个确定 bug —— 每次充电结束刷一屏「还原: cc/iin 写回失败，保留标记待重试」：

- **`charge_control_limit` 还原同步跳过**：apply_once 已在 v1.30.0 跳过注入，
  但 `release_to_system` 仍尝试还原，高通系统管控节点写不进去 → 标记永不清除、
  每轮刷日志。现还原侧也跳过并清除标记。
- **还原失败日志限频**：iin 等离线节点写回失败是常态，标记保留待重试是对的，
  但日志限频到 60 秒一条（logq），不再每 5 秒刷一条掩盖真正的问题。
- 回归 88 项全绿，单测 46 项。

---

## v1.34.0 · 作者版 / 用户版双版本构建

- 新增构建模式：`bash build.sh author`（作者版，明文不变）与 `bash build.sh user`
  （用户版，输出 `ChargeBoost-vX-user-rust-arm64.zip`）。
- **用户版脚本封装**：`service.sh` / `post-fs-data.sh` / `action.sh` / `selftest.sh` /
  `dryrun-init.sh` 换成 stub，正文加密存 `scripts/*.enc`；运行时由 `cbctl _dec`
  解密后 `eval`。`customize.sh` / `uninstall.sh` 保留明文，保证安装/卸载可靠。
- **用户版封条校验**：二进制内嵌作者名、`webroot/index.html`、`support_qr.png` 的
  SHA-256；发现作者被改、界面被换、赞赏码被删除/替换时拒绝运行（`restore`/`off`
  等还原命令放行）。作者版不启用封条。
- 读者需知：这些是**提高搬运门槛的封装/校验**，不是不可破解的 DRM；根设备上密钥
  随二进制分发，有逆向能力的人仍可解出。要真正防转卖需设备绑定/授权码。

---

## v1.33.3 · 支持作者卡片可放双码

- 「支持作者」改为二维码列表：微信赞赏码 + 预留支付宝收款码位，并排显示；
  文件不存在自动跳过（`onerror` 隐藏），不影响另一张。
- 说明：支付宝没有微信那种现成的「赞赏码」产品，个人收款用「收钱码」即可。

---

## v1.33.2 · 赞赏码加白边

- 赞赏码重裁为 640×640 并加 40px 白边，微信/相机识别率更稳（原图边距只有几像素）。

---

## v1.33.1 · 接入赞赏码

- 设置页「支持作者」卡片已接入作者的微信赞赏码（`webroot/support_qr.png`），
  显示 200px 二维码 +「微信扫一扫 · 赞赏码」。
- 赞赏完全自愿，不影响任何功能，无付费解锁。

---

## v1.33.0 · 「支持作者」入口（可选、默认隐藏）

- WebUI 设置页新增「支持作者」卡片：作者在 `index.html` 填 `SUPPORT_URL` / `SUPPORT_QR`
  后才显示；留空则整张卡片隐藏。
- 可填爱发电/赞赏页链接（按钮走 Android Intent 打开），也可放收款码图片。
- **完全自愿，不影响任何功能**；不设付费解锁。
- README 增加填写说明。

---

## v1.32.0 · 安装时显示机型对照（能不能用一目了然）

- **刷入时新增「机型对照」**：按 `ro.product.model` 匹配已知机型，直接打印：
  机型名、官方充电规格（11V/8.2A / 11V/9.1A / 20V/6A）、对照状态（已实测/理论可用/可试装）、
  以及**需要什么充电头**。适配结论里再加一行「→ 本机可用：90W 头即可 / 需 100W 头」。
- **修正 X100 系列规格**：只有标准版 X100 是 120W（20V/6A）；X100 Pro / s / s Pro 是
  100W（20V/5A），X100 Ultra 是 80W。维基把 Pro/s 写成 120W，与 vivo 官网参数页矛盾，
  以官网为准。
- **修正 README 对照表**：补充机型代码（V2309A / V2408A 等），并注明
  「对照表只作参考，实际以节点探测为准：有 fchg_fcc_ma 就能用」。
- 不含任何充电逻辑改动。

---

## v1.31.1 · 移除冗余的临时 root 判定

- **删除 `temp_root_detect` 与 `status` 的 `"temproot"` 字段**：该判定只认 KernelSU late-load
  的三个固定路径，对「提权拿 root」等其它临时方式一律误判为永久；而它唯一的作用是给临时 root
  用户禁用内核模块加载——但临时 root 提权后本来就能加载，这个限制没有意义。
- **删除 `crates/cb-hook` 整个 crate**：`ChargingHook` trait 与 `SysfsHook` 从未被 `cbctl` 引用，
  是纯死代码；配套的 `Privilege` 权限分层一并移除。
- 确认模块**不碰分区**：仅写 `/sys` 运行期节点、`/data/adb/chargeboost`、`/data/adb/modules`，
  临时 root（提权）下可正常使用，重启后不激活、重新提权后 `cbctl watch start` 即可。
- 回归 88 项全绿，单元测试 41 项，clippy 0 告警。

---

## v1.31.0 · 充电驱动内核观测（kdiag）

新增 `cbctl kdiag <start|stop|status>`：用**只读 kprobe** 观测 `power_supply_get_property`
被谁调用、读的是哪个属性，用于判断「功率上限卡在内核还是硬件」。

### 严格约束

- **只读**：只挂 `p:` kprobe，不挂 kretprobe、不用 eBPF、不加载内核模块，**绝不修改任何返回值**。
- **默认关闭**：只有显式 `kdiag start` 才动 tracing；`stop` 与 `status` 都还原状态。
- **不碰别人的数据**：只读 `trace` 里含自己探针名的行，**从不清空全局 buffer**
  （清空会丢掉系统其它 tracer 的数据）。
- **探针名固定** `cb_psp`，重复启动前先摘自己的旧探针，不会叠加。
- 幂等：`start` / `stop` 可重复执行。
- **流式读取 trace**：系统自身 tracepoint 已写 150 万行，全量读会超时；
  改为逐行流式 + 20 万行上限，真机 4 秒返回。

### 实测验证过的可行性

| 能力 | 结果 |
|---|---|
| tracefs / kprobe 挂载 | ✅ 实测成功，可抓 `prop=0x2f/0xc/0x11` 等属性 |
| kretprobe | ✅ 可挂（但本功能不用，只读） |
| eBPF 改返回值 | ❌ `CONFIG_BPF_KPROBE_OVERRIDE` 未开，充电函数不在 error_injection 白名单 |
| tracing instance | ❌ instance 内 `kprobe_events` 无写权限（SELinux），只能用全局目录 |

详见 `research/HOOK-FEASIBILITY.md`。

---

## v1.30.4 · 主卡片文案瘦身（界面更清爽）

- **主卡片右侧不再堆一长串**：原来 `8.36V / 1.47A 输入 · VFCP · 9V档 · 5V 低功率档`
  与 `注入 15.6A · 回读 15.6A · 实际 2.0A` 在窄屏上折成 2–3 行，把主卡片挤乱。
  现改为：
  - 第一行：`8.36V / 1.47A`（或 `输入遥测不可用`）
  - 第二行：`注入 15.6A` / `原厂算法托管` / `温度护栏生效中`
  - 协议、档位、11V 争取进度、回读/实际电流等细节收进长按提示（title），不占版面。
- **修复档位判定单位错误（真 bug）**：`chgv` 已换算成「伏」，但阈值仍写 6500/10500（毫伏），
  导致恒命中 `chgv < 6500` → 永远显示「5V 低功率」，和协议文案里的「9V档」同时出现、
  自相矛盾。现阈值改为 6.5 / 10.5 / 15 伏。
- 档位文案统一为 `5V 低功率` / `9V 档` / `11V 档` / `20V 档`，不再出现
  `9V档 · 5V 低功率档` 这种同时命中两个档位的矛盾文案。
- 纯前端改动，不改任何充电策略。

---

## v1.30.3 · i2cdump 不再把「没数据」当成寄存器值

- **修正 i2cdump 假数据**：`address`/`data` 是快充 IC 的 I2C 代理，**只有进入 VFCP 私有协议
  （充电中）才有意义**。未充电时 32 个寄存器全部读回 `0x0` —— 那不是寄存器值，是「没数据」。
  原先照样输出，看起来像成功读到基线，实际是假的。
- 现新增 `all_zero` 判定：全零时 `i2cdump` 明确提示「未进入 VFCP 私有协议，
  需插原装头充电中再跑」；`report` 同步跳过，不再往反馈里塞 32 个 `0x0`。
- 新增 3 项单测（零值识别、全零告警、真实值不告警）。

---

## v1.30.2 · 温度护栏提前介入

- **`temp_factor` 改用电池与 IC 温度较高者**：原先只看电池温度，高通机型 IC 温度恒为 0
  时形同虚设（v1.30.0 已修好 IC 温度读取）。仅影响 `smart=1`（智能档），满血模式不受影响。
- **游戏预设 `temp_stop` 50 → 46**：Neo12 实测电池 46–50℃ 时手机已自行压到 8W，
  模块 50℃ 才交回系统根本来不及。46℃ 让模块先于手机硬切介入，功率过渡更平滑。
- 新增 4 项 `temp_factor` 单测（电池/IC 取高、IC 缺失回退、各档位）。

> 说明：温度墙是 `>=` 触发，调低只能让模块更早交回系统，**不能阻止手机自己的温控**。
> 想在高电量下维持功率，仍需配合散热。

---

## v1.30.1 · 100W 头分档修正 + 估算口径掉档保护

- **100W 头不再被限得比 90W 头还死（关键）**：`iin_cap` 原先 `adpm >= 100 → 6000`
  直接套用了 120W 头的 20V/6A，但 100W 头只有 11V/9.1A、没有 20V 档。
  现改为 `>=120 → 6000` / `>=100 → 9100` / `>=80 → 8500`。
  `vin_cap_for` 同步修正：100W 头给 12000 而非 21000。
  实测 iQOO Neo12（fcc_max=17600）9V 档 fcc 目标 **11968 → 17600mA（+47%）**。
- **估算口径掉档保护**：高通机型 `t.pw` 来自 stm32 请求值（`psrc != "input"`），
  请求值 ≠ 实际值，按原阈值会误触发降流。现估算口径下要求基线 ≥25W 且掉到 35% 才判掉档。
- 新增 `iin_cap` 分档单测（含「100W 不得低于 90W」回归断言）。
- 回归 88 项全绿，单元测试增至 31 项。

---

## v1.30.0 · 高通（骁龙）机型适配修复

来自 iQOO Neo12（V2618A / canoe，第五代骁龙8至尊版）实机反馈，修复三个导致高通机型
「跑不满 + 日志刷屏」的 bug：

- **输入遥测回退（关键）**：高通机型没有 `cms_class/chg_voltage` 与 `ibus`，原先档位判定
  恒为 0，导致 11V 档争取（`tier_seek`）永不启动、9V 档封顶逻辑误触发。
  现新增 `eff_v` / `eff_i`：cms 缺失时自动回退到 stm32 的 `vbus` / `req_ibus`，
  档位判定、`soc_cap`、掉档重握手、心跳显示全部改用有效值。
  心跳不再出现「入0.00V/0A 70W」这种自相矛盾的行。
- **IC 温度多来源回退**：高通没有 `cms_class/chg_ic_temp`，原先恒为 0℃ 使 `ic_stop`
  温控形同虚设。现依次回退 `charge_sub_temp` → `stm32/bat_conn_temp`，
  并过滤 `-400` 这类无效哨兵值（不会误判成「很凉」）。
- **不再刷屏 cc 失败**：`charge_control_limit` 是高通系统管控节点，写入必然被驱动钳制。
  `apply_once` 现同步跳过（v1.8.1 只在预设时跳过），首次遇到时记一行说明，之后不再每次充电刷 20+ 条。
- 回归 88 项全绿，单元测试增至 29 项。

---

## v1.29.4 · 换头实测分析工具

- 新增 `cbctl headtest <采样CSV>`：按充电头标称功率分组，输出峰值/均值输入功率、
  电池侧峰值功率、主电压档位、温度峰值与 SOC 范围，直接用于 90W/120W 头对比。
- 配合 `headtest.sh` 采样脚本，换头后一条命令出结论，不用手工算。
- 单元测试增至 25 项，回归 88 项全绿。

---

## v1.29.3 · 反馈报告带 IC 寄存器基线

- `report` 新增 `IC寄存器:` 行，自动附带 `cbctl i2cdump` 的只读扫描结果，
  反馈时不用再单独跑命令。
- 只读且失败静默：节点缺失或无权限时该行直接省略，不影响反馈发送。
- 回归 88 项全绿，单元测试 18 项全过。

---

## v1.29.2 · I2C 只读探测（充电上限实验）

- 新增 `cbctl i2cdump`：通过 `vfcs_class/address` + `data` **只读**扫描 0x00–0x1F
  快充 IC 寄存器，输出地址/读数表，用于建立「提高充电上限」实验的寄存器基线。
- 严格只读：不提供任何写入路径；扫描前后自动复位 `address` 原值，不影响驱动自身访问。
- 节点缺失时给出明确提示并以退出码 1 结束，不静默失败。
- 新增 6 项单元测试（地址格式、空表渲染、缺失节点等）。

---

## v1.29.1 · hook 后端骨架 + 临时 root 识别

- **cb-hook 骨架**：新增 `ChargingHook` 接口（`privilege` / `available` / `state` / `arm` / `disarm`）
  与 `SysfsHook` 默认实现，4 项单元测试。所有后端默认关闭，未启用时行为与旧版一致。
- **临时 root 识别**：新增 `temp_root_detect`，`status` 增加 `"temproot":0/1` 字段；
  `report` 在临时 root 下明确标注「内核 hook 不可用，其余功能正常」。
- **权限分层**：`Privilege::Kernel` 在临时 root 下 `available()` 返回 false，
  保证 KernelSU late-load 用户不会误触发内核模块路径；sysfs/i2c 路径照常可用。
- 回归 88 项全绿，单元测试 11 项全过。

---

## v1.29.0 · 底层重构（行为不变）

本版是纯重构，充电策略、配置、WebUI、CLI 行为与 v1.28.9 完全一致（88 项回归全过）。

- **拆分 workspace**：`cbctl`（命令/策略/看门狗）、`cb-core`（纯逻辑）、`cb-hook`（hook 后端接口，
  默认关闭）、`xtask`（版本同步与确定性打包）。
- **抽出 cb-core**：配置结构/解析/边界钳制与 `clamp_fcc`/`pct_ma`/`vin_cap` 变为无 IO 纯函数，
  新增 7 项单元测试，可在没有设备的机器上直接验证。
- **删除死代码**：`bst_start`、`run_boost_worker`、`chgopt_apply`（v1.28.6 移除高压加速后的残留）。
  `bst_*` 配置与 status 字段保留为 legacy，保证旧配置文件与 WebUI 兼容。
- **统一错误出口**：散落的 `println!("ERR ...") + exit(1)` 收敛到 `die()`，对外输出格式与退出码不变。
- **构建**：`cargo xtask version` 从单一版本源写 `module.prop`；`cargo xtask package` 出确定性 zip。

---

## v1.28.9 · 轮询延迟优化

- 看门狗进程启动时把 `comm` 设为 `cbctl_loop`。
- `cbst` 的身份校验优先用内建 `read` 读 `/proc/<pid>/comm`（0 个外部进程），
  不再每次轮询 fork `tr` 解析 cmdline；旧核心仍自动回退 cmdline 校验。
- 实测 `cbst` 单次从 ~23ms 回落到 ~18ms（20 次总耗时 0.46s → 0.36s），
  `status fresh` 不变（~15ms）。

---

## v1.28.8 · 监测优化

- **降额回升改双条件**：除了“实测功率回到峰值 80%”，新增“电池 ≤38℃ 且 IC ≤45℃、SOC≤80%、
  功率≥15W 持续 30 秒”也放宽 5%，避免高电量/高温后一直卡在降流状态。
- **心跳补 CV 与握手**：`cv=xxxxmV hs=0/1`，方便判断是否提前收流。
- **反馈报告补线材/握手/CV**：`线材: ... 握手: ... CV: ...mV`。
- **CV 压低提示**：检测到 `constant_charge_voltage < 4300mV` 且模块未接管 CV 时，日志限频提示，
  需要时可 `set cv 4500`。
- 其余沿用 v1.28.7 修复版。

---

## 📣 本版要点（v1.11.2）

从 v1.7.5（上次公开版）到现在的主要变化：

**充电策略**
- 档位优先：原装头卡 9V / 120W 头卡 11V 时，自动把输入上限顶到充电器能力并有限次重握手争取高压档
- 按充电器自适应：90W 头 12V/8.5A、120W 头 21V/6A，不再写死 20V 导致掉 9V
- 掉档不再硬补：降流重试 + 稳定回升，功率锯齿消失
- 双温墙独立阈值：电池 45℃ / 充电 IC 72℃
- 骁龙 vivo 机型可试装（已确认节点存在，未做长时间实充验证）

**数据与界面**
- 统计页 2.0：输入/电池双口径功率 + 效率曲线、开始/停止录制、基线对比、全屏横屏、CSV 导出
- 日志心跳：每 60 秒一行完整状态，日志面板可滑动、5 秒刷新、上限 1MB
- 自动识别模块管理器（SukiSU Nova/Ultra、KernelSU、APatch、Magisk）并标识

**修掉的 bug**
- 一键反馈不跳邮箱（am 退出码假成功 + 后台启动限制，现降级分享面板）
- 界面电流 1000 倍显示错位、9V 误标 DCP、死节点误选
- 智能档绕过降额、恢复原厂只重置前几项、模式切换不高亮
- status 延迟 1283ms → 200ms

**适配**
X300 Pro / X200 Pro / X200s 已实测；X300、X200 其余、Z10 Turbo+ 理论可用。

## 二改线（鱼鱼）

### v1.28.7 · 修复「重新协商」偶发卡死
- `reneg` 改为后台任务：点按钮立即返回，不再等 protocol_exit/disable_charge 的 sysfs 写入，
  UI 不会被阻塞。
- 残留自愈升级：后台任务超过 15 秒未结束视为卡死，看门狗直接强杀并恢复
  `disable_charge=0` / `debug_chg_protocol_exit=0`，不会再出现“点了没反应、充电也不恢复”。
- 所有失败/提前返回路径都补上 `pulse_end`，不再遗留脉冲标记。
- 回归 88 项全绿。

**源码级加固（本次修复版）**
- 在线判定：`usb/online`、`primary_chg/online`、`ac/online` 明确存在时以它们为准；
  只有电池状态为 `Charging/Full` 时才允许在 online 全 0 的情况下兜底，
  避免拔线后残留 `ibus` 把界面翻回“充电中”。
- 功率与电流单位：`adapter_power_max` 的 mW 读数归一为 W；µA/mA 体系按节点实际量程换算；
  输入功率为 0 而电池功率有效时回退 `pw=bwp`、`psrc=bat`。
- 充电器档位：90W → 12V/8.5A、120W → 21V/6A、45W → 9V/5A；`iin` 写入前按当前档位再钳制。
- PID 安全：`wd.pid`、`pulse.pid`、`boost.pid` 全部用 `/proc/<pid>/cmdline` 校验
  `cbctl _loop` / `_reneg` / `_boost` 身份，避免 PID 复用误杀；自身 PID 永远排除。
- 脉冲与满电维护：`pulse_release` 只有清 0 成功才删标记；`full.hold` 在 SOC>95 时
  重新施加 bypass 与 2000mA；`full_byp_save/restore` 回读确认，保存失败不写 bypass。
- 释放流程：`off`、`restore`、`set enabled 0`、`preset stock` 统一走 `release_all`，
  先撤模块注入再交回原厂/预设，不再出现“关了还在写”的残留。
- 看门狗：`wd_start/wd_stop/run_loop` 用 PID 身份判定，`watch stop` 杀后确认进程消失；
  并发 `watch start` 只保留一个 `_loop`。
- 看门狗补漏：`pulse_cleanup` 把 `_loop` 也视为有效发起者，WebUI 状态轮询不会再把
  正在进行的档位重握手/满电脉冲清 0；`watch stop` 退出时同时释放
  `disable_charge` 与 `debug_chg_protocol_exit`；`wd_alive` 在 `wd.pid` 丢失时用
  `loop.lock/pid` 兜底。
- 卸载脚本：`uninstall.sh` 杀 `wd.pid` 前同样校验 `/proc/<pid>/cmdline`，避免 PID 复用误杀。
- 卸载兜底：`cbctl` 缺位时按快照还原只挑**可写**节点，且优先 `primary_chg/charger/main/mtk_charger`；
  以前 `ps_pick` 按 glob 顺序取第一个同名节点，可能写到 `usb/input_current_limit` 这类只读镜像上，
  看着"还原了"实际没写进去。
- 开机自愈：`service.sh` 清理上次断充脉冲改为按 `pulsefix` 退出码记录，失败时明确写"清理失败、
  标记已保留"，不再无条件输出"已放开"。
- 配置健壮性：`Config::sanitize` 先把布尔项（`enabled/auto/watchdog/temp_guard/raise_only/
  htccc_off/smart/scene_auto/bst_auto/tier_seek`）钳到 0/1；手改配置写成 `enabled=2` 时
  不会再出现"开关看着是开的、实际功能不生效"。
- 构建与脚本：`build.sh test` 不再覆盖 `module/bin/libexec/cbctl` 的 arm64 发布二进制；
  `cbst` 读快照前校验 `wd.pid` 身份；`ic_stop` 默认值统一为 60℃。
- 验证：`selftest.sh` 88 项全绿，`cargo clippy --release` 零告警；
  arm64 核心已用 `aarch64-unknown-linux-musl` 重建。

### v1.28.6 · 换掉高压加速，改为「重新协商」
- **移除高压加速**：自动触发与手动「触发/停止还原」全部拿掉。实测这个序列只会先断充、再掉功率，
  对 11V 握手没帮助，还要改写充电 IC 寄存器。
- **新增「重新协商」**：WebUI 按钮 / `cbctl reneg`。走 `debug_chg_protocol_exit`（不可用时回退
  `disable_charge`），轮询确认 VBUS 掉到 5V 以下才返回成功；会短暂断充 1–5 秒，适合卡在
  5V / 9V 小电流时手动踢一次。
- WebUI 移除「二、高压加速」卡片与「充电自动加速」开关；`bst_*` 配置项保留兼容但不再使用。
- 回归 88 项全绿。

### v1.28.5 · 时区原生化 + 两处稳定性优化
- **时区修复做进 Rust 源码**：`ensure_tz()` 在首次格式化时间前按 `date +%z` 注入 POSIX `TZ`
  （如 `LOC-08`），不再依赖包装器；`TZ=Asia/Shanghai` 这类 musl 不认的名字会被覆盖，
  只保留 POSIX 形态（冒号开头或含数字）与 `CB_TZ` 显式覆盖。
- **档位争取延后**：首次重握手从插线 40 秒改为 **180 秒**。实测手机自身 11V 窗口约在 4 分钟后
  才出现，40 秒就断充会打断它的爬升；后续尝试仍间隔 180 秒、最多 3 次。
- **看门狗重启退避**：连续 5 次拉起失败后 sleep 300 秒再试，避免二进制无法执行时每 15 秒刷日志。
- 回归 88 项全绿。

### v1.28.4 · 时区注入加固
- 包装器不再只在 `TZ` 为空时注入，而是**始终按 `date +%z` 生成 POSIX TZ**（如 `LOC-08`）。
  原因：环境里已有的 `TZ` 可能是 `Asia/Shanghai` 这类 musl 不认的名字，会让核心退回 UTC。
- 保留 `CB_TZ` 显式覆盖（排查/特殊时区用）。
- 仅改包装器，核心二进制不变（sha256 仍为 `e7348aed…`）；其余同 v1.28.3。

### v1.28.3 · Rust 核心同步 + 时区修复
- 同步上游 Rust 核心更新：`status` 增加 `"core":"rust"`；`report`/`brief` 自动附带核心类型与
  二进制 SHA-256 短指纹；`watch stop` 优先按 `wd.pid` 精确停止、干跑模式不再全局清扫真机看门狗；
  `setsid` 由核心内部在 fork 后完成。
- **修复 Rust 核心时区**：静态 musl 的 `localtime` 只认 POSIX `TZ`，Android 没有 `/etc/localtime`，
  日志/报告会按 UTC 输出（比本地少 8 小时，日志甚至倒序）。包装器现在按 `date +%z` 自动注入
  POSIX `TZ`（如 `LOC-08`），已有 `TZ` 时不覆盖。
- 包装器保留相对路径修复与 `setsid` 兜底。
- 核心二进制 sha256：`e7348aed886c3962483f87d32b65a3199575836a034ddb2c99caa90cea04c3ea`

### v1.28.2（Rust 核心重构版）
- **核心引擎重构为 Rust**：将 2860 行 `bin/cbctl` Shell 控制核心重构为零外部依赖的 Rust 静态二进制（`bin/libexec/cbctl`，`aarch64-unknown-linux-musl` 静态链接、stripped，无 libc 版本依赖），100% 保持原有策略、WebUI、配置与 CLI 兼容，原版 `selftest.sh` 88 项全量回归 `PASS=88 FAIL=0`。
- **包装器相对路径修复**：`bin/cbctl` 改为 `case "$0" in */*) _d=${0%/*} ;; *) _d=. ;; esac`，修复 `cd bin && sh cbctl status` 相对路径找不到二进制的问题。
- **真正 `setsid` 脱离会话**：`watch start` 与 `boost` 在 `fork` 后 `exec` 前通过 `pre_exec` 立刻调用 `setsid()`，避免 WebUI/管理器桥接退出时带走后台看门狗。
- **可追溯核心标识**：`status` JSON 新增 `"core":"rust"`；`report` / `brief` 反馈报告自动附带核心类型与二进制 SHA-256 短指纹，便于区分 Shell 版与 Rust 版反馈。
- **防误杀看门狗**：`watch stop` 优先精确停止 `wd.pid` 记录的进程；干跑测试模式（`CB_DRYRUN=1`）绝不再全局清扫真机看门狗进程。


### v1.28.1 · 稳定性修复（实测 1%→85% 原厂曲线后）
- **单实例守卫**：`_loop` 启动时用 `mkdir` 原子锁 + 活 pid 检查，杜绝两个看门狗同时跑。
  V2509A 反馈里出现「一个循环在 boost、另一个在 seek」的互踩，就是这类问题。
- **boost / seek 互斥**：`tier_seek=1` 时不再自动高压加速；boost 结束后 120 秒内不争取档位。
- **掉档 SOC 上限 70 → 55**：高电量自然降功率不再被误判成掉档（V2509A 在 SOC69% 被误降
  13046→11089，后半程只有 9V/2A）。
- **“9V 低功率”提示改为持续 30 秒才记录**：v1.28.0 判据只看瞬时 ibus，一次充电刷了 40 条误报。
- **重握手回退**：协议退出（`debug_chg_protocol_exit`）没让 VBUS 掉下来时，同一次尝试内
  继续回退 `disable_charge`，不再白白浪费一次机会（V2509A 第 2/3 次“未获节点确认”）。
- **IC 温度保护可调**：WebUI 新增「IC 温度保护」滑块（40–80℃，默认 60，老配置保留原值）；
  新增回差——IC 降到阈值-6℃、电池降到阈值-2℃ 才恢复接管，避免阈值附近反复 release。
- **cc 注入失败计数**：与 fcc 一样失败 2 次后本次充电不再写，日志带上驱动实际回读值
  （平板等机型原来每 60 秒刷一条"注入 cc 失败"）。
- **适配器功率不可读提示**：`adapter_power_max=0` 时 status 输出 `adpna`、WebUI 提示条标注，
  反馈里也会给出警告（这类机型 vin/iin 分档与档位争取本来就失效）。
- 回归 88 项全绿（新增「boost 后不争取档位」「SOC60 自然降功率不降额」「IC 回差」）。

### v1.28.0 · 11V 相关修复（实机实测 10.63V / 峰值 82.9W）
- **换档冷却**：`chg_voltage` 跳变 ≥1.5V 后 15 秒内不判掉档、不降额，并把检测基准重建到当前功率。
  修掉「11V→5V 正常换档被当掉档」导致本会话 fcc 从 15600 连降到 11271 的问题。
- **`tier_seek` 加 SOC 闸门**：只在 SOC 5–45% 尝试。实测 SOC55% 时 3 次重握手全部回到 9.5V，纯掉功率。
- **`rehandshake` 时序修正**：实测 `disable_charge=1` 要 1.6–2.0 秒才真掉 VBUS，旧版固定 1 秒就写回 0；
  现在优先 `vfcs/debug_chg_protocol_exit`（实测 1 秒内掉 5V），并轮询 `chg_voltage<5000` 确认掉电才放开；
  只有真掉电才算一次成功尝试。`pulse_cleanup` 新增协议退出残留清理（防崩溃后停在"有电压没电流"）。
- **误报修正**：BMS 限流日志只对 `adapter_power_max≥60W` 记录；「疑似 QC2.0」改为中性提示
  （实测 100W PD 头 9V/2A 也命中旧判据）。
- **实测（X300 Pro / 原装 90W 头 + 原装 A-to-C 8A 线）**：SOC 31–34% 时手机自行进 11V 档（10.63V，峰值 82.9W）；
  高电量只给 9V 档，属固件策略；11V 窗口窄 + 温度墙 + BMS CV，模块无法「全程 90W」。
- 回归 81 项全绿（新增「SOC50 不触发档位优先」「换档瞬态不触发降额」）。

### v1.27.1 · 修运行日志只显示 1 行、不能滚
- 后端 `log 100` 实际能返回 100 行（真机验证过），但经过 WebUI 桥接后
  前端只拿到 1 行——桥接把多行输出压成了一行。
- 现在后端把换行换成记录分隔符 `0x1E` **压成单行传输**，前端再拆回多行。
  这样不管桥接怎么处理换行，内容都不会丢。
- 面板本身固定 163px 高、`overflow-y:auto`，行数够了就能上下滑。



### v1.27.0 · 玻璃只保留给夜路
- **奶蛙 / 受难 / 奶油**：卡片和底栏恢复成普通实底白（`var(--card)` = 0.94），
  不做毛玻璃，背景图只在页面上、不进卡片。相关玻璃规则已删。
- **夜路**：仍是液态玻璃（卡片 0.018 极透、无模糊；导航/操作条 0.09 + blur(10px)）。
- 夜路底部导航再实一档：0.055 → **0.09**（比卡片实得多，图标文字看得清）。
- 修掉一处冲突：夜路导航里 `blur(10px)` 后面跟着 `none`，把模糊又取消了。
- 底部按钮去掉多余模糊（浅色背景用实底）。



### v1.26.1 · 修滑块白条 + 导航实一档 + 背景选项精简
- **滑块白条**：轨道的未填充段写死了米白 `#f0e7d2`，在夜路上就是一根白棍。
  这个颜色在 `::-webkit-slider-runnable-track` 伪元素里，之前只改了外层元素所以没生效。
  现在深色下改成半透明白（0.18）。
- **底部导航实一档**：0.022 → **0.055**，操作条同步。卡片保持极透。
- **背景选项去掉「无」**：现在只有 奶蛙 / 受难 / 奶油 / 夜路 四个；
  之前存过「无」的会自动回退到奶蛙。
- 「背景」两字字号 11 → **9.5px**，按钮内边距收窄；
  背景行改成不换行，状态徽章固定在右侧同一排。



### v1.26.0 · 每个背景单独的通透浓度
不同背景的亮度和复杂度差很多，同一个透明度不可能都合适。现在分别定义：

| 背景 | 卡片浓度 | 模糊 | 说明 |
|---|---|---|---|
| 奶蛙 | 0.52 | 10px | 浅色 + 密集线条，需要一点厚度压住纹理 |
| 受难 | 0.44 | 10px | 中灰有图案，中等浓度 |
| 奶油 | 0.38 | 12px | 最浅最干净，可以透一些 |
| 夜路 | 0.018 | 无 | 深色照片，极薄才有夜色 |
| 无 | 0.72 | 无 | 纯色背景，本来就没有东西可透 |

底部导航和操作条按同一比例跟着走（夜路除外，那套单独定义）。



### v1.25.2 · 底部导航与操作条也改成通透
之前只把卡片做透了，底部那两条还是深棕实底，颜色对不上：
- 导航胶囊：深棕 `rgba(38,32,25,.26)` → **浅白 0.022 + 无模糊 + 0.15 描边**
- 操作条：同上
- 「恢复原厂 / 重启看门狗」两个按钮：0.12 深底 → **0.045 浅玻璃**
- 导航文字与按钮文字加暗影，在清晰背景上依然看得清
- 「应用」保持金色实底（主操作要显眼）



### v1.25.1 · 真·通透：去掉模糊
之前一直觉得"不够通透"，根子在**模糊**：只要 `backdrop-filter: blur()`，
背后的树影、灯光就被糊掉，怎么调透明度都是"隔着毛玻璃"。

这版：
- 卡片 **去掉所有背景模糊**，填充降到 0.018（几乎只剩一层膜）
- 四格数据同样处理（0.022）
- 描边 0.15
- 文字加双层暗影（`0 1px 3px` + `0 0 8px`），在清晰背景上依然读得清

现在卡片背后是**清晰的夜景**，不是雾。



### v1.25.0 · 修正：大面积不能用小按钮的浓度
反复试出来的结论，记在这里免得以后再踩：

- **按钮只有 60px 宽**，背后是一小块背景，10% 白色 = 一层薄纱，看起来通透。
- **卡片 380px 宽**，背后是一大片暖橙光斑，同样 10% 白色 = 整片被提亮成雾，
  树影、光斑的细节全被盖掉。

所以两者**不能数值相同**：
- 卡片：0.050 / 0.016 / 0.010 / 0.036 四段渐变 + `blur(6px)`，保留背景细节
- 背景按钮：0.10 + 0.22，保持原样（面积小，浓一点也仍然是"透"的）
- 卡内四格数据：0.055（它也比按钮大得多）



### v1.24.9 · 卡片完全按背景按钮的样式
- 卡片：`rgba(255,246,232,.10)` 填充 + `rgba(255,240,214,.22)` 描边，
  **不加背景模糊**（之前加 blur 会把它压成一层灰雾，暖光透不出来）。
- 四格数据、↺ 圆钮、状态徽章全部改成同一组值。



### v1.24.8 · 回到 1.24.3 的观感（之前做灰了）
对比截图后确认：1.24.3 的卡片是**透亮**的（暖光能直接透出来），
而我按「按钮 0.10 + 模糊」统一之后，卡片变成一层灰雾。

- 卡片恢复 1.24.3 的四段渐变（0.055 / 0.018 / 0.012 / 0.040）+ `blur(6px)` + 描边 0.14。
- 背景按钮恢复原样：0.10 填充 + 0.22 描边，**不加模糊**（模糊会让它和背景混成灰）。
- 徽章 0.12 / 0.24，四格数据 0.09 / 0.20，↺ 圆钮 0.12 / 0.26，都按 1.24.3 的档位。



### v1.24.7 · 全部按 v1.24.3 背景按钮的质感来做
以 1.24.3 顶部那排背景按钮为准（填充 0.10 + 描边 0.22）：

| 元素 | 参数 |
|---|---|
| 卡片 | 0.10 填充 / 0.22 描边 / blur(7px) |
| 背景按钮 | 同上 |
| 徽章、↺ 圆钮、四格数据 | 同上 |

卡片从渐变改成单色半透明，和按钮完全同一套值。



### v1.24.6 · 卡片与背景按钮改成完全同一套参数
前几版在「更透 / 更实」之间来回猜，这版不再猜：

**卡片、背景按钮、徽章、↺ 圆钮、四格数据，全部用同一组值**：
- 填充 `rgba(255,246,232,.05)`
- 描边 `rgba(255,240,214,.16)`
- 模糊 `blur(7px) saturate(145%)`

卡片不再是渐变（之前有四段不同的透明度），改成和按钮一样的单色半透明。



### v1.24.5 · 全部玻璃统一到「几乎全透」
上一版把方向搞反了（把卡片做厚了）。这版全部拉到同一档极透：

| 元素 | 填充 |
|---|---|
| 卡片（四段渐变） | 0.045 / 0.012 / 0.008 / 0.030 |
| 背景按钮、徽章、↺ 圆钮、四格数据 | **0.030** |
| 描边 | **0.14** |
| 模糊 | **blur(6px)** |
| 导航胶囊 / 操作条 | 0.26~0.30（深底是半透明黑，比白更透）|

现在所有玻璃元素都是同一层极薄的膜，背景完整透出来。



### v1.24.4 · 玻璃透明度全面统一到 0.10 一档
之前卡片和顶部按钮的透度差太远（卡片 0.012~0.055，按钮 0.10），看起来是两种材质。
现在统一：

| 元素 | 填充 |
|---|---|
| 卡片（四段渐变） | 0.125 / 0.085 / 0.075 / 0.105 |
| 背景按钮、徽章、↺ 圆钮、四格数据 | **0.10** |
| 描边 | 统一 0.20 |
| 模糊 | 统一 `blur(9px) saturate(150%)` |

选中的背景按钮仍保持金色实底。



### v1.24.3 · 补上卡内的白色小面板
上一版只改了「卡片外壳」，卡里面的小组件还是白底，在深色下像贴了膏药：
- 四格数据（输入/电池/电量/温度）→ 半透明深底
- 「峰值 · 时长 · 已充」那条 → 深底 + 金色「查看统计」
- 参数行右侧的「↺」圆钮 → 深底浅字，按下变金色
- 电量进度条底槽、滑块轨道、开关底座与圆点
- 徽章、统计页的 `sum` 格子、顶部背景选择按钮、诊断代码块

一共补了 **24 条**深色覆盖。



### v1.24.2 · 夜路再透一档（接近纯玻璃）
- 卡面填充 0.10/0.035/0.028/0.075 → **0.055/0.018/0.012/0.04**
- 模糊 9px → **7px**，描边 0.20 → 0.16
- 背景暗纱 10/4/14% → **5/1.5/8%**（几乎不压暗）
- 导航胶囊 0.52/0.42 → **0.38/0.30**，操作条同步



### v1.24.1 · 夜路再通透一档
- 背景暗纱从 28/16/34% 降到 **10/4/14%**，夜色本身更清楚。
- 卡面填充从 0.16/0.08/0.07/0.13 降到 **0.10/0.035/0.028/0.075**，
  模糊 13px → **9px**，描边 0.28 → 0.20。
- 文字加一层 `0 1px 2px rgba(0,0,0,.55)` 暗影——卡面更透之后靠它保证清晰。
- 底部导航胶囊同样减薄（0.72/0.62 → 0.52/0.42）。



### v1.24.0 · 夜路改成真正的深色模式
上一版把深色照片压白，等于白换背景。这版是完整暗色主题：
- **背景保持夜色**，只压一层很淡的暗纱（上 28% / 中 16% / 下 34%），
  提中间调但不去掉氛围。
- **卡片转暗**：深棕半透明玻璃 + 暖白描边，那圈亮边在深色底上更明显。
- **文字转浅**：标题、卡片标题、参数名、数值、日志全部换成暖白；
  次要说明用暖灰。
- **选项卡/按钮**：深底浅字；选中的用金色渐变 + 深字（保持对比）。
- **曲线**：网格线和坐标文字跟着换色（原来固定深色，在夜路上几乎看不见）。
- 底部导航、操作条、toast、警告条同步深色配色。

切回奶蛙/受难/奶油会自动恢复浅色主题。



### v1.23.1 · 修夜路背景下的显示崩坏
深色背景一上，三个问题同时暴露：
- **曲线区变成一块白板**：画布一直用 `alpha:false`（不透明）并先铺一层米白底。
  现在 5 个画布全部改成 `alpha:true` + `clearRect`，曲线直接浮在玻璃卡片上。
- **标题和文字几乎看不见**：深色照片当底时，深色文字对比度不够。
  给夜路背景压一层暖白薄纱（上 62% / 中 50% / 下 58%），保留夜色氛围但字看得清。
- **底部导航糊成灰饼**：深背景 + 半透明浅色 = 脏灰。
  夜路下把导航和操作条的白色不透明度提到 0.62~0.72。



### v1.23.0 · 新增背景「夜路」
- 背景选择器里多一项「夜路」：夜色树林小路 + 坐在路沿的奶蛙，暖色路灯光。
- 图片压缩到 820px 宽 WebP（137 KB），内联进单文件 WebUI，
  仍然不加载任何外部资源。
- 选它会记住，下次打开自动恢复。



### v1.22.1 · 跟手光斑加强（上一版太暗看不见）
- 光斑半径 120px → 160px，中心亮度 .70 → .98，中间加一层暖色过渡。
- 按下时**整张卡片的边环也亮起来**（边框变白、外圈光晕），轻点就能看到反馈，
  不用真的拖动。
- 加了一个内部计数钩子，方便确认事件到底有没有触发。



### v1.22.0 · 按住滑动，光斑跟着手指走
- 手指按住任意卡片并滑动时，卡面上会有一团柔光**跟着手指移动**，
  像压着一块真玻璃。松手光斑淡出。
- 光斑用 CSS 变量 `--mx/--my` 定位 + `radial-gradient` 绘制，
  `touchmove` 全部走 `requestAnimationFrame` 节流，不拖累滚动。
- 主卡（功率卡）原来有自己的不透明渐变底，会盖住玻璃；现在改成半透明的暖色薄纱，
  也能跟着一起透。



### v1.21.2 · 修「那一圈不显示」
- 卡片上一直挂着 `contain:paint`，它会把元素**自身**的 box-shadow 也裁掉，
  所以外圈亮环、光晕全被吃掉——参数写了但看不见。
- 去掉 `contain:paint`（保留 `overflow:hidden` 做圆角裁剪），
  现在外圈 1px 亮环 + 18px 光晕能正常显示。



### v1.21.1 · 通透玻璃 + 一圈亮边
参考 SukiSU 那种质感重做：
- **填充大幅降低**（卡面 0.18~0.42，原来是 0.26~0.62）——背景图能清楚透出来
- **模糊从 34px 降到 13px**：不再"糊成一团"，是轻微磨砂
- **一圈亮边**：外圈 1px 亮环 + 18px 柔和光晕 + 内侧第二圈细线，
  卡片边缘会像玻璃片一样"立"起来
- 导航胶囊（16px 模糊）、操作条同步这套参数



### v1.21.0 · 满血版液态玻璃
- 卡片、底部导航胶囊、操作条全部升级成「满血玻璃」：
  · 模糊从 20px 提到 **34px**，饱和度 205%，亮度 +7%——背景图案透出来更"化开"
  · 卡面加**斜向多层渐变**（左上亮、中段透、右下回光），不是平铺一块白
  · **四边内高光**：顶部 1.5px 镜面亮线、底部反光、左右边缘光
  · 双层投影（柔和外扩 + 近距贴地），做出"玻璃有厚度"的感觉
  · 导航胶囊模糊更高（36px），悬浮感更强
- 底部导航再抬高 8px（离底 18px）。
- 回归 78 项保持全绿。

⚠ 这版是所有版本里 GPU 开销最大的一次（每张卡片都在做背景模糊 + 多层渐变）。
   如果滑动明显变卡，回一句，我把卡片降级成「半透明但无模糊」。



### v1.20.2 · 卡片统一液态玻璃 + 导航栏上移悬浮
- 所有卡片（功率、模式、场景、开关、加速、参数、节点、日志、诊断）统一成液态玻璃：
  半透明 + 背景模糊 + 内侧高光边，背景图案会从卡片后面透出来。
- 底部导航从贴边全宽改成**悬浮胶囊**：左右各留 10px、圆角 26px、
  离屏幕底部 10px（加上安全区），看起来是浮在内容上的。
- 内容底部留白、toast 位置按胶囊新位置调整。



### v1.20.1 · 操作条改成内容里的一块（不再悬浮）
- 「恢复原厂 / 重启看门狗 / 应用」原来固定在屏幕底部，盖在内容上。
- 现在改成内容流里的一个圆角玻璃块，位置在所有页内容之后、反馈区之前，
  跟着页面一起滚动，不再遮挡内容。
- 底部导航栏仍然固定（切页用），toast 位置相应下移。



### v1.20.0 · 每个参数右侧加「↺ 恢复默认」
- 参数行右侧多了一个圆形小按钮，点一下就把该参数恢复默认并立即写入。
- 按钮长按提示里会显示这个参数的默认值，例如「恢复默认（15.6 A）」。
- 默认值与底部「恢复原厂」写入的值一致：
  申请电流 / 恒流 / 限流 / 输入上限 / 截止电压 = 0（不接管），
  温度保护 45℃、电量上限 100%、看门狗间隔 2 秒。
- 误调某个参数后不用再点整页的「恢复原厂」。



### v1.19.4 · 底部按钮改成圆角胶囊
- 「恢复原厂 / 重启看门狗 / 应用」三个按钮圆角从 15px 加到 19px，
  配上半透明磨砂底和一层内侧高光，和下面的液态玻璃导航栏统一。
- 按下去仍有轻微缩放反馈。



### v1.19.3 · 底部缝隙修掉 + 液态玻璃质感
- **缝隙**：操作条原来按 `54px` 定位，而导航栏实际高度是「内容 + 安全区」，
  两者差十几像素，中间就透出一条背景。现在统一用 `--tabh:58px` 变量，
  导航栏高度和操作条定位都从它算，严丝合缝。
- **液态玻璃**：底部操作条和导航栏都改成半透明 + 背景模糊 + 顶部高光：
  `backdrop-filter: blur(22px) saturate(180%)`，配一条 1px 白色高光边，
  滚动的背景会从玻璃后面透出来。
- 内容区底部留白、toast 位置同步按新高度调整，不再被底栏压住。



### v1.19.2 · 修复 v1.19.1 的「buildSwitches is not defined」
- v1.19.1 在恢复参数区代码时，替换区间算错，**误删了 177 个函数**
  （`buildSwitches` / `buildPresets` / `pollOnce` 等），界面直接报脚本错误。
- 这次以 v1.17.1 的完整前端为基底重做，**只做结构插入，不替换任何函数体**：
  函数数 217 → 220（只新增 `switchTab` / `bindTabs`），其余原样保留。
- 页面结构保持 v1.19.1 的规划：
  监控（功率 + 模式 + 场景）、策略（开关 + 加速）、参数（垂直列表）、设置（节点 + 日志 + 诊断）。



### v1.19.1 · 模式/场景挪到监控页，参数回到原始列表
- 「模式」「场景」两张卡从策略页移到**监控页**，和功率曲线放在一起，
  充电时切换预设不用来回切页。
- 策略页现在只剩「一、开关」和「二、高压加速」。
- 参数页恢复成最初的**垂直列表**（8 个滑块一列，没有分块、没有横滑）。



### v1.19.0 · 整页拆成四个分页 + 底部导航
按需求把整个界面分成四页，底部固定导航栏切换（微信底栏那种）：

- **监控**：功率大数字、实时曲线、输入/电池/电量/温度、本次峰值
- **策略**：模式、场景、开关、高压加速
- **参数**：8 个可调参数（回到最初的垂直列表）
- **设置**：充电节点表、运行日志、诊断

底部导航栏固定在屏幕最下，「应用」按钮条移到导航栏上方，始终可见。
切回监控页会重绘曲线（隐藏页的 canvas 尺寸为 0，不重绘会空白）。
记住上次停留的页面。



### v1.18.2 · 参数区：一整页横向排列三个分区
前两版试过「整页横滑切换」和「顶部标签栏」，都不是想要的样子。
这版按需求做成：**一屏之内横向并排三个分区，左右滑动查看**。

- 电流（申请电流 / 电池恒流 / 输入限流）
- 电压（输入上限 / 截止电压）
- 保护（温度 / 电量上限 / 看门狗间隔）

每块宽度约一屏的 74%，右侧会露出下一块的边缘，能看出来可以往右滑。
不再有标签栏，也不是一页一页切换——就是同一页里横着排。

保留：滚动页面时滑块不响应（防误触）、长按参数名恢复默认。



### v1.18.1 · 参数分组改成顶部标签栏（酷安首页那种）
- v1.18.0 做成了纯横滑分页，方向对但少了一排可见的分组名。
- 现在参数区顶部是「电流 | 电压 | 保护」三个标签，选中项带下划线：
  · 点标签直接切到对应组
  · 也可以左右滑内容切换，标签高亮会同步
- 页内不再重复显示分组名（已经提到标签栏上）。



### v1.18.0 · 参数区改成横滑分页 + 防误触
用户反馈：参数滑块容易误触，误触后又不知道默认值是多少。这版针对这两点改：

- **参数区从「上下一条长列表」改成「横向三页」**：
  电流（申请电流 / 电池恒流 / 输入限流）、电压（上限 / 截止）、
  保护（温度 / 电量上限 / 看门狗间隔）。左右滑切换，底部小点提示第几页，
  页面不再需要上下滚一长条才能看全参数。
- **滚动时滑块不响应**：页面正在上下滚动时手指划过滑块，参数会被弹回原值，
  不会因为翻页顺手改掉设置（横向滑参数页不受影响）。
- **长按参数名恢复默认**：误触后按住参数名 0.5 秒，直接回到默认并写入，
  提示「已恢复默认」。
- 后台同步过来的值会记录为「上一个有效值」，防误触不会把刚同步的值也弹回去。
- 回归 78 项保持全绿。



### v1.17.1 · 滚动卡顿的真正元凶：content-visibility
- 卡片上一直带着 `content-visibility:auto; contain-intrinsic-size:auto 260px;`。
  它的意思是"离屏的卡片先按 260px 估算高度，滚过去再实际渲染"——
  于是**滚动过程中浏览器每帧都要重新估算高度并改布局**，WebView 里这个实现尤其差，
  表现就是"偶尔卡一下、位置还会轻微跳"。
- 全页一共 8 张卡片，根本没有虚拟化的必要，直接去掉。
- 大数字的 `filter: drop-shadow(...)` 改成 `text-shadow`：前者会为大数字单独开一层合成，
  滚动时整层重绘；后者只是文字渲染的一部分。
- 滚动时的降级只保留状态点动画（阴影留在合成层里，去掉反而触发重绘）。
- 回归 78 项保持全绿。



### v1.17.0 · 真凶：实时采集把 mW 当 W 存了
- v1.16.9 只清理了「从 curve.csv 解析」这条路径，但曲线还有**第二条通路**：
  录制时 `pushDetail()` 直接吃 `st.bwp`，而它是 **mW**；`chart` 解析文件得到的是 **W**。
  两条通路混在同一个 `DET.pwout` 里，于是新录的数据照样显示成几万瓦、效率几万%。
- 修复：`pushDetail` 入参统一为 W（`nf(st.bwp) / 1000`）；
  `pushDetail` 内部与渲染前再加 300W 上限兜底，两条通路都不会再混单位。
- 回归 78 项保持全绿。



### v1.16.9 · 修统计页「峰值电池 49771W / 效率 85432.9%」
- 现象：统计页显示「峰值电池 49771W」「平均效率 85432.9%」，正好是真实值的 **1000 倍**。
- 根因**不在后端**：真机实测 `vbat 3420000µV × ibat 1483000µA → bwp=5071mW`（5.07W）完全正确。
  那组离谱数字是**旧版本留在 localStorage 里的曲线数据**——早期版本电池功率单位错过，
  而 v1.16.8 让"恢复的历史曲线"显示出来后，正好把这批脏数据暴露了。
- 修复：
  - `DET` / 基线存储加版本号（v2），版本不符直接丢弃并重存，旧数据不会再现。
  - 解析曲线时加合理性兜底：单点功率 >300W 视为单位异常（输入点丢弃、电池点归零）。
  - 渲染前再挡一层：整段最大值 >300W 就整段丢弃。
- 回归 78 项保持全绿。



### v1.16.8 · 统计页支持按住拖动查点（Scene 那种）
- 三张图（功率 / 效率 / 温度）**共享同一个选中点**：按住任意一张左右拖，
  其他两张的准线一起跟着走，数值直接画在 canvas 里。
- 松手保留选中，图上方小字显示「第 N/M 点 · 输入W / 电池W · 温度 · 电量」；
  重新打开统计页会清空。
- **打开统计页后数据冻结**：原来每 10 秒自动刷新，你正按着某点时曲线会整体左移、
  手指下的点"跑掉"。现在只在打开时拉一次（Scene 也是这么做的）。
- 性能做法（重点，避免卡顿）：
  - `touchmove` 只记坐标 + 标脏，重绘全部丢进 `requestAnimationFrame`
  - **拖动过程完全不碰 DOM**（准线/圆点/数值都画在 canvas 里）
  - 松手时才做一次完整 DOM 更新
  - 数据仍是 300 点降采样，单帧重绘约 1~3ms
- 回归 78 项保持全绿。



### v1.16.7 · 滑动掉帧：滚动时关掉常驻动画与 GPU 滤镜
延迟已经压到 17ms，剩下的"偶尔卡一下"不是数据慢，是**渲染**：
- `.dot.on` 挂着 `animation: pulse 2.4s infinite`，滚动时仍在每帧改变透明度；
- 大数字 `.pw` 用了 `filter: drop-shadow(...)`，每秒重绘都要走一遍 GPU 滤镜；
- 全屏背景层是 `position:fixed` 但没有独立合成层，滚动时会跟着重绘；
- 卡片阴影 `box-shadow` 在滚动中也参与重绘。

处理：
- 滚动期间给 `<body>` 加 `cb-scrolling`，临时关掉 `pulse` 动画、`drop-shadow` 和卡片阴影；
  停手 400ms 后自动恢复（视觉上只有滚动时略微变"素"，停手立刻回原样）。
- 背景层加 `transform:translateZ(0)` + `will-change:transform`，提升为独立合成层，
  滚动时不再重绘背景图。
- 滚动处理器本身保持零 DOM 查询：只切一次类名，用 `passive` 监听。

回归 78 项保持全绿。



### v1.16.6 · 流畅度：首屏秒开 + 自适应轮询 + 跳过重复重绘
延迟拆开看，现在的构成是：
```
cbst 自身 10~20ms（看门狗在跑时）  +  桥接 RPC 50~100ms  ≈  60~120ms
```
桥接那一跳是宿主（SukiSU/WebUI）的 RPC 开销，模块这边碰不到；
能优化的只有「少发请求」和「让等待不被看见」：

- **首屏秒开**：上次的 status 存进 localStorage，打开界面立刻渲染一份，
  再等真实数据覆盖。以前每次都要对着 `--` 空白等一次 RPC。
- **轮询自适应**：充电中 1.5s，**没插线时 5s**。大部分时间用户没在充电，
  这一项直接省掉约 70% 的无谓请求。
- **曲线脏检查**：同一份快照（ts 与点数都没变）不再重绘 canvas。
  轮询 1.5s、快照 2~8s，多数轮次图是完全一样的，以前白画。
- 页面切后台现在真的停（v1.16.5 已修），回前台由 visibilitychange 唤醒。

补一句实测口径：看门狗**没在跑**时（模块停用/没开总开关），`cbst` 会兜底去跑
完整的 `cbctl status`，那一次是 120ms 量级；看门狗在跑时才是 10~20ms。
所以看到延迟忽高忽低，先确认「看门狗运行中」这个灯是亮的。

回归 78 项保持全绿。



### v1.16.5 · 把审查剩余项一次修完
**读数正确性**
- `rd()` 不清临时变量：节点存在但内容为空时，`read` 立即 EOF，会**沿用上一次的值**
  （不同节点之间串数据）。改为每次先清空。
- `unit_probe` 优先采信节点名自带的单位后缀（`fchg_fcc_ma` 就是 mA），
  再退到整机单位体系，最后才用当前值——避免节点读 0 时把 mA 当 µA 写 1000 倍。
- 会话「已充 mAh」改成先除后乘：`15600mA×120s` 原本已占 32 位上限 88%，
  boost 的 16000mA 会溢出成负数。

**状态与一致性**
- 快照桶号改为「数据落盘成功后才写」，避免失败时"桶是新的、数据是旧的"。
- 真拔线时清 `REHS`：否则 60 秒内再插线会被当成同一会话，`tier.n` 已到 3 就直接放弃尝试。
- `off.ts` 清理后写回当前时间而不是删除（上一版已改），避免清理每 ~7 秒重跑。
- 协商窗口不再把「会话峰值」重置成瞬时值（峰值只升不降的约定要成立）。
- `cfg_fcc=0`（原厂托管）时不再打「降流 1000 → 4000」这种假日志。
- `bst_stop` 清理被 boost 污染的 `orig.conf` 条目（只删标记不够，释放时会把 boost 目标当原值写回）。

**WebUI**
- 曲线时间轴改用「首末两点时间戳」算跨度：滑动窗口后 `-Xmin` 不再越走越偏。
- `status JSON` 解析失败连续两次就把关键数字打成 `--`，不再停在过期画面。
- 统计页默认看**实时曲线**（以前非录制态展示的是上一次手动录制的旧数据，和主卡片对不上）。
- `pollOnce(init)` 参数真正生效：用户操作后强制刷新并绕过缓存。
- 页面切到后台**真的停轮询**（原来是每 600ms 自己调自己空转），回前台自动恢复。
- 启动守卫改成「成功后才置位」，几个兜底入口不再被提前锁死。
- 恢复的历史曲线现在会标「历史」并正常显示（以前读出来就被丢弃，白存白写）。
- `curve stop` 改为追加：`充一段→拔插→再充→停止` 不再丢前半段。

回归 **78 项**保持全绿。



### v1.16.4 · 修审查发现的 2 个 P0 + 1 个 blocker
**B1 关模块后可能永久不充电**
`off/restore` 的顺序是「先交回、最后杀看门狗」。若看门狗正停在断充脉冲
（`disable_charge` 1→sleep 1→0）里被 kill，节点就钉在 1；而 TERM trap 不回收它，
`pulse_cleanup` 又因为「<20 秒就跳过」不肯动手 → 手机不充电直到重启。
现改为：先停看门狗 → 回收脉冲 → 再交回；TERM trap 里也强制写 0 并清标记；
脉冲残留判定从「看时间」改成「看发起方进程还在不在」（新增 `pulse.pid`）。

**P0-1 关掉总开关后界面永久定格**
`cbst` 只检查 `kill -0 看门狗` 和「快照非空」，不看数据新旧。而停用分支
（`enabled=0`/`watchdog=0`）既不写快照也不删旧快照 → 界面一直重发最后一份数据，
功率/SOC/温度全部冻住且无任何提示。现在停用分支直接删快照，`cbst` 自然回退到现算。

**P0-2 轮询撞上写快照，界面报「status 输出非法」**
快照原来是 `> status.cache` 截断重写，`status_json` 由三十多条 printf 逐段输出，
写窗口内读到的是 0 字节或半截 JSON。现在改为 tmp + `mv` 原子替换；
`cbst` 和 `status` 读缓存前都校验「含 `"ts":` 且以 `}` 结尾」，不完整就重算。

**其他修复**
- 拔线清理补 `FULLH/FULLP`：否则满电标记活到下一次插线，新会话第一轮就把 fcc
  写到 DT 上限，绕过 30 秒协商窗口。
- 电量停充（SOC_HOLD）不再短路拔线清理：以前拔线后 `disable_charge` 留在 1，
  再插线只要电量没掉 2% 就充不进电。
- 满电维护写 `fcc`/`cc` 前补 `snap_orig` + `mk`，卸载/拔线能真正还原。
- `noop.iin/noop.vin` 在拔线时清理：换充电器/线后重新判断。
- `set enabled 0` 现在真的交回系统（以前只改配置，节点保持注入值）。
- `off.ts` 清理后写当前时间而不是删除：避免整个拔线清理每 ~7 秒重跑一遍。
- 安装时清掉旧格式 `status.cache`。
- 未插线时轮询从 `interval` 降到 5 秒（没充电时无事可做）。
- `cbst` 兜底路径改用 `dirname` + 可读性判断（解包丢执行位也能用）。
- 前端：`curve stop` 判断后端 errno（不再把"未在录制"报成成功）；
  `apply/restore/watch` 给足超时预算（默认 2.6s 会误报失败）；
  轮询用快照 `ts` 去重（同一份数据不再重复塞进曲线）。
- 回归 **78 项**（新增半截快照回退、cbst 完整性等断言）。

**审查里确认但本轮未做的**（都在 WebUI，优先级低）：
统计页与主卡片数据源不同、`histT0` 不随滑动更新、`detLoad` 恢复的数据被丢弃、
JSON 解析失败时保留旧值、`pollOnce(init)` 是死参数、后台 600ms 空转。



### v1.16.3 · 界面轮询延迟：33ms → 11ms
先把延迟拆开量（本机 proot，`sh -c ':'` 基线 5.6ms）：

| 路径 | 耗时 | 外部进程 |
|---|---|---|
| `cbctl status`（命中 2 秒缓存） | 33ms | 2（date + cat）|
| `cbctl status fresh`（重算） | 79ms | 2 |
| `cbctl alive`（只解析脚本） | 23ms | 0 |

结论很清楚：**光"让 shell 把 2600 行、106KB 的 cbctl 解析一遍"就要 18ms**，
而 WebUI 每 1.5 秒就轮询一次，这笔解析费完全是白花的。

- **新增 `bin/cbst` 快路径**（十几行）：看门狗活着就直接把看门狗写好的快照吐出来，
  内建 `read`+`printf`、**0 个外部进程**；看门狗不在（停用/崩溃）才 `exec` 回 `cbctl status` 重算，
  界面不会显示陈数据。实测 **33ms → 11ms**。
- **看门狗每轮落一份状态快照**（`status.cache` + 2 秒桶标记），轮询的数据源变成"读文件"，
  不再每次重算；直接调 `cbctl status` 的客户端也能吃到这份快照。
- WebUI 轮询改走 `cbst`，失败自动退回 `status`（旧版模块没 `cbst` 也能用）。
- 回归 **77 项**（新增：cbst 快照命中 / 无看门狗回退 / 快照与 status 键一致 / 看门狗写快照）。

**剩下的延迟下限**（说清楚，免得期待过高）：
- `sh` 自身启动 ≈ 5.6ms（本机）、真机 10~30ms —— 这是"能跑脚本"的最低消费
- 桥接 exec（Shizuku / ksu 每次 RPC）50~100ms —— 这条路走不通就没法再降，
  除非界面能收到推送（模块没有反向通道）
- 看门狗采样间隔 2 秒（功率稳定时自适应到最多 8 秒）—— 这是"数据新鲜度"的硬上限；
  想更快只能把 `interval` 调到 1，代价是更费电

### v1.16.2 · 遥测单位不再骗人 + 读节点彻底不 spawn 进程
- **电池电流单位判反会放大 1000 倍**：旧逻辑按「读数 ≥100000 就当 µA」判断，
  可满电维护、涓流充电时电池电流本来就小（µA 体系报 50000 = 50mA），
  会被当成 mA 而 ×1000 → 显示 50A、会话「已充 mAh」多算 1000 倍。
  现在新增整机单位体系判定（读 `constant_charge_current_max` 量级：4000000=µA / 4000=mA），
  小读数按体系解释；再叠一层兜底：>20A 的电池电流不可能，自动 ÷1000 反推。
- **`read_all` 不再 spawn `grep`**：25 个节点以前用一次 `grep -H .` 批量读
  （已经是"1 个进程读 25 个值"，但 Shizuku 下这 1 个进程就要 50~100ms），
  现在 26 次内建 `read`，微秒级。看门狗单轮外部进程从 2 个（grep+sleep）降到
  **只有 `date` 和 `sleep`**，也就是"没有可再砍的了"。
- 回归 **72 项**（新增：µA 体系小电流不放大、mA 体系小电流仍 ×1000、异常大电流兜底反推）。
- 实测外部进程（PATH 桩统计，12 秒窗口）：看门狗 **63 → 12**，剩下的只有 `date` 和 `sleep`
  （以前是 33 个 `cat` + 9 个 `grep` + 10 个 `rm` + 9 个 `date`）；单次 `status` **26 → 3**、
  `apply`（热缓存）**20 → 3**。也就是说每轮注入已经没有任何"读节点"的进程了。

### v1.16.1 · 修 5 处「静默失效」，看门狗 fork 砍掉 80%
- **管理器 / 会话统计 / PD 协议 / 节点表电流 一直是空值**：这几处写了 `$(<文件)`。
  那是 **bash 扩展**，Android 的 mksh（和 dash 表现一致）只会返回空串，不报错、但值是空的。
  受影响：SukiSU / APatch / Magisk 标识永远显示「未知管理」；统计页「峰值 · 时长 · 已充」
  永远 `--`；没有 `supports_usb_power_delivery` 标签的机型认不出 PD/PPS；节点表 ibat 恒 0。
  现在全部改成内建 `read`，并新增 4 条断言锁死。
- **探测缓存从上线起一次都没命中过**：`probe.cache` 写完才 `touch .probe.mk`，
  「cache 比 mk 新」永远不成立 → 每次 `status` 都全量重探（类目录解析 + DT 扫描 + 重写缓存）。
  现在探测时刻写进 cache 自己（`PB_TS`），1 小时内直接复用；`nodes fresh` 仍可强制重探。
- **温度护栏每 2 秒刷一条日志，还每 2 秒重探一次节点**：超温期间日志被刷爆（1MB 上限里全是同一句），
  `release_to_system()` 里的 `probe_nodes` 每轮重跑。现在只在「进入 / 退出护栏」各做一次，
  进出各一条日志。顺带修了「刚插线就超温」时护栏把 fcc 抬到 DT 上限的问题——没接管过就不写。
- **iin 钳制值没有过期机制**（v1.16.0 只给 fcc 加了）：驱动把 iin 钳到一个低值后，
  整段充电都按低值跑。现在 fcc / iin 同一套「10 分钟过期后重试更高值」；
  点【应用】也会清掉**全部** `clamp.*` / `bad.*`（以前只清 fcc）。
- **断充脉冲半路被杀会一直不充电**：`disable_charge` 先写 1、sleep 1、再写 0，
  中间被系统回收，节点就停在 1，表现为「模块卸了/重启前手机充不进电」。
  现在脉冲前后落时间戳标记，任何一次 cbctl 启动或开机服务发现标记超过 20 秒就强制放开。
- **从 v1.15.x 热更上来的兼容**：旧版 `clamp.*` 没有时间戳文件，按「无法判断新旧 = 过期」清掉，
  否则升级后旧钳制值会继续把功率压住。
- **回归 69 项**（新增 14 项：会话统计、管理器缓存与旧格式自愈、节点表 ibat、探测缓存命中、
  护栏去重、iin 钳制过期、无时间戳钳制当过期、断充残留自愈 / 脉冲进行中不误清）。
  这些断言在原版上跑是 12 红。

**顺便把看门狗的开销砍了**（Shizuku 下 fork 50~100ms，普通环境 5~20ms，每 2 秒一轮）
- 实测外部进程数（用 PATH 桩统计，不含 sh 自身）：
  **看门狗循环 10 秒 63 → 12 个**；`apply` 22 → 14（热缓存）/ 20 → 4；
  `status` 26 → 4。本机（proot，fork≈4ms）实测 `apply` 388ms → 173ms、`status` 237ms → 87ms。
  真机上 fork 更贵，差距会更大。
- 读单值文件一律用内建 `read`（新增 `rdf` / `rdfa`），`cat` 全部去掉；
  时间统一用进程启动取一次的 `NOW`，看门狗每轮刷新，`date` 从每轮 10 次降到 1 次。
- `snap_orig` / `orig_of` 以前每个节点都要 `grep`(+`sed`)，现在快照读进内存后 0 进程；
  同一键多次出现时仍按旧语义取第一条。
- `soc_cap` / `smart_target` / `temp_factor` / `adp_max` / `iin_cap` / `vin_cap` /
  `near_ma` / `put_ma` / `unit_probe` / `clamp_fcc` 等热函数改成写全局变量，
  不再靠 `$(...)` 取返回值（原函数保留，兼容旧调用点）。
- `mkdir` / `chmod` 数据目录、`rm -f` 标记文件、日志大小检查（改每 20 条一次）
  都先判断存在，省掉固定 fork。
- WebUI：点【开始录制】会立刻弹一条「已停止，数据已保存」（`rec` 异步还没更新）——已删。
  统计页的录制时长 / 总能量 / 平均功率、功率图横轴、CSV 时间列原来写死 **1.5 秒/点**，
  而看门狗实际是 2~8 秒自适应——录 10 分钟能算成 4 分钟。现在全部按后端时间戳算，
  实时小曲线的时间轴也改成真实经过时间。
  另外 `recStart`（录制起点过滤）以前恒为 0，等于没生效；现在从 `curve status` 取真实起点，
  打开统计页只看本轮录制的点。

### v1.16.0 · 钳制值不再永久锁死功率
- 用户日志：配置 `fcc=12000`，但心跳一直是 `fcc=6000`、实际只有 4A、功率 24W。
  原因是某次写入被驱动钳到 6000 后记录成 `clamp.fcc=6000`，而**这个记录没有过期机制**，
  之后每次注入都被压到 6000，峰值 76W 再也回不去。
- 现在 `clamp.*` 带时间戳，**满 10 分钟自动失效并重试一次更高值**；
  拔线时仍会清空。用户手动点【应用】也照旧清空。
- 顺带修了 `clamp_fresh()` 里 mksh 不支持嵌套引号取值导致永远返回空的问题。
- 回归 55 项（新增「钳制过期可恢复」「未过期仍生效」两项）。



### v1.15.9 · 档位跳变不再误判掉档
- 用户日志显示：11V 档握手成功后（实测 10569mV），10 秒内掉回 7.63V，
  接着又回 9V——这种**档位切换本身会让功率瞬间掉到很低**。
- 模块此前把它当成「功率掉档」，连续降流三次（15600→13260→12426→10562），
  之后整段充电都按降额跑，峰值 76W 再也回不去。
- 现在识别**输入电压跳变 ≥1.5V** 视为协议重新协商，不计入掉档、不降流。
- 回归 52 项（新增「档位跳变不降额」）。



### v1.15.8 · 修 WebUI「status 输出非法」
- v1.15.6 重写 status 输出时漏掉了 `enabled/auto/watchdog/temp_guard/raise_only/htccc_off`
  六个开关变量的赋值，导致 JSON 里出现 `"enabled":,"auto":,` 这样的空值，
  WebUI 解析失败 → 界面所有数值变成「—」，并提示「status 输出非法」。
- 已补回全部赋值；自检新增 3 条 JSON 合法性断言（字段存在 / 无空值 / 花括号成对），
  回归 51 项全绿。



### v1.15.7 · 修满电维护被回升抵消 + 高电量误判掉档
- 实测日志：`满电维护: 100% 已降低申请电流` 的同一秒又出现
  `降流回升: 14960 → 15708 mA`，刚降下去就被抬回满额，满电维护形同虚设。
  现规定：**满电维护期间禁止降流回升**。
- 另一处：SOC 76% 时功率从 76W 自然降到 33W（接近满电的正常曲线），
  却被判成「功率掉档」并降额 17600→14960，此后整段充电都按降额跑。
  现规定：**SOC > 70% 不再判定掉档**（那一段功率下降是 BMS 正常行为）。
- 回归 48 项（新增满电不回升、高 SOC 不降额两项断言）。



### v1.15.6 · WebUI 卡顿优化（减少 fork）
- **根因**：Shizuku 环境下单次 fork 约 0.05~0.1 秒（比普通 Linux 慢一个数量级）。
  原来 `status` 路径上有 40+ 次 fork（`cat`/`tr`/`sed`/`$(jnum …)`/`ls|cut`），累计 1.4 秒，
  而 WebUI 每 1.5 秒轮询一次 —— 界面等于一直卡着。
- 节点读取 `cat|tr` → shell 内建 `read`（每次省两个进程）。
- 版本号读取 `sed` → 内建 `read` 循环。
- 探测缓存 60 秒 → 1 小时，新鲜度判断用 `-nt` 代替 `stat`（节点路径运行期不变）。
- `nodes` 默认走缓存路径，`nodes fresh` 才强制重探。
- `status` 去掉 30 多个 `$(jnum …)` 子 shell，改为内联赋值。
- `emit` 去掉 `ls|cut` 管道，字符串转义条件化。
- 新增 `status` 2 秒结果缓存（时间桶），`status fresh` 可绕过；
  WebUI 连续轮询时直接读缓存文件，不再每次重算。
- 回归 45 项保持全绿。



### v1.15.5 · 默认不再自动重握手（修掉电）
- **实测确认**：一天内触发 **31 次**档位重握手，每次都是一次 `disable_charge` 断充，
  用户看到的功率曲线就是「65W → 0W → 65W」的锯齿。
- 而重握手从 v1.12.4 上线至今**没有一次成功上到 11V**，收益未证实、副作用明确。
- 新增开关「协议档位争取」（`tier_seek`），**默认关闭**：
  关闭时完全不主动断充，只做稳定的 fcc 注入；需要试的时候手动打开。
- 回归 45 项（新增「默认不自动重握手」）。



### v1.15.4 · 减少无效反馈
- 反馈报告开头新增状态警告：**模块未启用**或**当前未在充电**时直接写在最前面，
  并说明该怎么做，避免收到没有充电过程、无法分析的反馈。
- 未插线时点【开始录制】会提示「先插上充电器再录制」，
  不再出现「开始→停止，本段 0 点」这种白忙一趟的情况。



### v1.15.3 · 无输入遥测机型适配
- 新机型（如 V2618A）`cms_class` 里没有 `ibus/chg_voltage`，模块此前会显示
  「入 0.00V / 0A」+「已连接，等待协议握手」，看着像没在充，实际在跑 70W。
- 现在明确显示「输入遥测不可用 · 功率按电池侧估算」，并把鼠标长按提示写明原因。
- 档位未知时不再拼出「VFCP · 档」这种残句，改为只显示 `VFCP`。
- 「注入/回读」后面补上**实际电流**，能一眼看出是 BMS 在限流还是模块没写进去。
- IC 温度读不到的机型（显示 0.0℃）现在改为提示说明「IC 温度墙不会生效」。
- 新增 BMS 限流识别：申请 ≥10A 但实际长期 <2.5A 时记一条日志，
  说明这是 BMS 的间歇充电策略，不是模块故障。



### v1.15.2 · 一致性收尾
- 输入限流滑块上限 6000 → **8500**，与脚本允许范围一致（此前滑块拖不到 8.5A）。
- 看门狗间隔滑块 1–10 → **1–30**，与脚本校验范围一致。
- 删除已无引用的 `IIN_MAX` 常量；源码/界面注释不再写死版本号，避免每次发版都要改。



### v1.15.0 · 功率与握手逻辑修正（44 项回归）
- **修 9V 档自我限功率**：`soc_cap()` 原来把 9V 档上限按固定 `IIN_MAX=6000` 计算，
  15600mA 申请会被压成 11856mA；现改为按充电器能力计算。
- **修输入限流配置被截断**：`iin=8500` 过去会被 `load_cfg/set` 强制改回 6000。
- **不再主动破坏协议**：预设/场景不再自动改写 `input_voltage_limit` 和 `input_current_limit`，
  满电维护也不再写这两个节点；它们由系统与充电器协商。
- **握手状态机修正**：协议稳定后才允许最多 3 次纯重握手；不再预先写 vin/iin；
  已到 11V 后绝不再主动断充；每次重握手后重新进入 30 秒不写窗口。
- **护栏顺序修正**：温度/电量保护先于协商等待，不会再出现 30 秒内护栏失效。
- **遥测修正**：输入电流为 0 时不再用电池功率冒充输入功率；`ac/online` 纳入在线判断；
  无输入功率时不累计“已充 mAh”。
- **文案修正**：只有低电量才显示预充电；9V 可在快充确认时显示 VFCP；满电维护不再虚称写了 5V/3A。
- **SOC 上限完整闭环**：`disable_charge=1` 写后回读确认；回落、设为 0、关闭、恢复原厂、卸载都能解除；
  写入失败不伪造保持标记，后续可重试。
- **重握手不再无限重置**：主动重握手期间离线保留计数；两次写均回读确认，失败也占用尝试次数但不伪造协商窗口。
- **自动加速/降额边界**：协商窗口内不启动自动加速；BSTS 只在真实尝试后记录；软启动不参与掉档；
  未知适配器不再被旧 6A 帽压住；5% 回升显式写入，不被 near_ma 容差吞掉。
- **离线恢复**：真拔线恢复满电 bypass 与已写节点；卸载显式写 `disable_charge=0`。
- 回归自检扩展到 **44 项**，覆盖协商期不写、护栏有效、9V 不自限、11V 不重试、SOC 停充/恢复/退出等场景。



### v1.14.0 · 不再干扰协议握手（QC2.0 回落问题）
- **现象**：插原装 120W 头，协议回落成 **QC 2.0（9V/2A ≈17W）**，远低于 VFCP 应有的功率。
- **根因**：模块在插线瞬间就开始写 `fchg_fcc_ma`，而 vivo 私有协议此时还在协商，
  被干扰后降到通用 QC2.0。
- **修复**：插线后 **30 秒内只读不写**，等 VFCP 协商完成再接管；30~40 秒做 6A 软启动。
- 新增协议回落检测：若 30 秒后仍是 9V 且电流 <2.2A，日志提示「疑似 QC2.0，建议拔插一次充电器重新协商」。
- 自检同步更新（软启动/降额断言落在协商窗口之外），20/20 通过。



### v1.13.2 · 默认关闭自动高压加速（停充元凶）
- 实测：SOC 49% 插 120W 头时「自动高压加速」被触发，
  它往 `vfcs_class` / `stm32_debug` 写私有寄存器后，**输入电流直接掉到 0（停充）**，
  执行 `bst stop` + `restore` 后立即恢复到 1898mA。
- `cfg_bst_auto` 默认值改为 **0**（关闭）。手动触发仍可用（按钮/命令），但不再自动执行。
- 这个功能是从别处移植的激进序列，不同机型寄存器布局不同，自动跑风险太高。



### v1.13.1 · 识别「摆设节点」，不再瞎写 iin/vin
- 实测：`primary_chg/input_current_limit` 原值 **2A**，实际却跑 **5.4A**；
  `input_voltage_limit` 原值 **4.4V**，实际却在 **8.9V** 工作。
- 说明这两个节点在 X300 这一类机型上**不控制真实输入**，是摆设或只读镜像：
  写了不生效，写大（比如 21V）还会让协商失败直接停充（v1.13.0 遇到的那次）。
- 现在会自动识别：若「节点值 × 2 < 实测输入电流」→ 判定摆设，本次充电不再写它。
- `vin` 默认也不再主动写，只有用户显式设置且不超过线材能力时才尝试。
- fcc（VFCP 申请额度）仍正常运行，那才是真正有效的控制点。



### v1.13.0 · 修「充电直接停摆」（严重）
- **现象**：插 120W 头充电，`ibus=0`、`usb/online=0`、SOC 从 53% 一路掉到 49%（在放电），
  但充电器明明给了 9V 电压。
- **根因**：模块只按充电头能力把 `input_voltage_limit` 写成 **21000mV（21V）**，
  而这根线握手信息是 `default_cable(11V/4A)` —— **线只支持 11V**。
  协商 21V 失败后充电器保留 9V 但不再给电流，等于停充。
  执行 `cbctl restore` 交回系统后 `ibus` 立即恢复到 1903mA，验证了这个判断。
- **修复**：新增 `cable_vmax()`，优先解析 `stm32/cable_matched` 的 `default_cable(xV/yA)` 电压，
  `vin_cap()` 取「充电头能力」与「线材能力」的较小值；写入前再硬钳一次，用户配置 21000 也会被压到 11000。
- 单测：`11V/4A` 线 → 11000 / `20V` 线 → 20000 / `9V` 线 → 9000。
- 注意事项：**C2C:6A 是充电器侧标识，不代表线能吃 20V**，解析时不能拿它当依据。



### v1.12.8 · 修电池侧功率 32 位溢出（重大）
- **Android mksh 的 `$((...))` 是 32 位运算**，即使 `getconf LONG_BIT=64`。
  `vbat(µV) × ibat(µA)` ≈ 4.2e13 直接溢出成负数，除以 1e9 得 0。
- 结果：**电池侧功率长期恒为 0**，统计页「峰值电池 / 平均效率 / 效率曲线」全部失真，
  `curve.csv` 第三列也是垃圾值。
- 改为先降到 mV×mA 再乘：`(vbat/1000) × (ibat/1000) / 1000`，实测 4.016V×10.42A → 41862mW ✓
- 同时修 120W 头在 9V 档被锁 6A：`iin_cap()` 对 ≥100W 也返回 8500（20V 档会被驱动钳回 6A，安全）。



### v1.12.7 · 修「一直显示争取 11V」
- 实测电量 1%、电池 3.0V 时，充电器在 5V 档做**预充电保护**（BMS 强制涓流），
  但界面仍显示「争取 11V」，看着像一直卡住。
- 档位标签改为按**实际电压**分阶段：
  `5V 档 → 预充电（电量极低，BMS 保护）` / `9V 档 → 争取 11V（N/3）` / `9V 大电流` / `11V 档`。
- 「输入限流低于 X W 头能力」的日志改为读实际适配器功率（此前写死 90W，120W 头也显示 90W）。



### v1.12.6 · 自查修复（4 个 bug）
- **致命**：`applyMgr` 里调用了不存在的 `s()` 函数，每次状态刷新都抛 ReferenceError，
  导致管理器识别后的其余初始化被中断。
- **档位状态机死锁**：状态机写「最多 3 次」，但重握手条件仍是旧的 `tn < 2`（只给 2 次），
  `tn` 永远到不了 3 → 永远切不到 `hi9`，界面卡在「正在争取 11V（第 2/3 次）」却不再尝试。
  已统一为 3 次（单测验证：3 次后正确切换 hi9 / 上到 11V 则切 on11）。
- **录制段丢失**：拔线时 `curve.csv` 被清空，若正在录制，前一段直接没了。现改为追加进 `curve.session`。
- **旧数据误导**：后端没有曲线时，统计页仍显示 localStorage 里的旧数据。现标记 `DET.live`，
  没有实时数据就显示「暂无数据 · 插线充电后自动记录」。
- 打开统计页会先同步后端录制状态，刷新页面后按钮不再显示错。



### v1.12.5 · 修瞬时掉档误增降流 + 措辞
- 用户日志出现 `功率掉档: 实测 116mW / 峰值 56941mW`：重协商瞬间的近零采样被当成掉档，
  触发一次多余的 15600→13260 降流，随后又立刻回升，来回折腾。
- 现在 `st_pw < 800` 的采样不参与掉档计数（当作无效帧）。
- 「高压加速」不再断言「充电器/线不是 vivo 私有快充」（仅凭 9V 电压下不了这个结论），
  改为「当前输入 x mV（9V 档），尝试推动高压握手」。



### v1.12.4 · 档位改「先 11V 后 9V」状态机
- 之前盲目重握手两次就放弃，没有明确目标值。
- 现在三阶段：
  `seek11` 明确以 **11V / 8.5A** 为目标握手（vin 写 12000 才允许协商上 11V），最多 3 次 →
  `on11` 实测 10~14V 判定成功并记日志 →
  `hi9` 三次仍失败才退回 **9V 大电流（8.5A）**，之后不再无谓重握手。
- 界面档位标签会显示当前阶段：`正在争取 11V/8.5A（第 N/3 次）` / `9V 大电流模式`。
- 拔线重置状态机，下次插线重新争取。



### v1.12.3 · 修 90W 头被输入限流卡在 55W
- 用户反馈 X300「峰值 55W 跑不上去」，配置 `iin=6000`、90W 原装头。
  日志 `入9.37V/5A 55W` → 9.37×6 ≈ 56W，**瓶颈是输入限流不是协议**。
- 90W 头满功率需要 8.2A 输入，6A 时只能到约 56W。
- 后端：`adpmax ≥ 80` 且 `cfg_iin < 7000` 时按充电器能力注入（最高 8.5A），并记一条限频日志。
- 前端：参数区检测到「大功率充电器 + 输入限流偏低」时提示建议值。
- 心跳日志新增 `adp=… iin=… eff=… tier=…`，下次排障一眼看到瓶颈在哪。



### v1.12.2 · 录制按钮接回后端（真录制）
- 上一版采样搬到后端后，录制按钮只剩前端过滤，等于失效。
- 现在按钮直接控制后端：
  `curve start` 打起点 → 采样自动归入本段 →
  `curve stop` 把这段抽出来存 `curve.session` 并返回点数 → `curve clear` 清空。
- 统计页优先显示「已录制的这一段」；没有录制段时显示实时全量曲线。
- 录制中熄屏、关 WebUI 都不影响，因为记录在后端。



### v1.12.1 · 曲线深度审查修复
- **修长输出截断**：`curve` 一次 900 行约 26KB，会被 WebUI 桥接截断（v1.7.6 的老坑）。
  现改为后端等间隔降采样，默认输出 300 点（约 9KB），保留首尾。
- **修 awk 保留字炸掉**：抽样脚本用 `next` 作变量名（awk 保留字），导致输出 0 行；改用 `nxt`。
- **修录制按钮失效**：采样搬后端后，录制按钮仍在操作本地数组。
  现改为记录时间起点，只显示该时间之后的曲线，按钮重新有意义。
- **省 fork**：采样复用轮首 `tick` 不再调用 `date`；文件滚动从每轮 `wc -l` 改为每 30 轮查一次文件大小。



### v1.12.0 · 曲线改后端采样（熄屏也记录）
- **问题**：统计页曲线由前端轮询采集，熄屏后 `document.hidden` 直接跳过，
  导致熄屏充一小时打开统计页是空的（只有心跳日志有记录）。
- **改法**：采样搬到看门狗，每轮把 `时间,输入W,电池W,温度,电量` 追加到 `curve.csv`；
  前端打开统计页时通过新增的 `cbctl curve` 拉取，页面可见时每 10 秒同步。
- 拔线时把本次曲线存为 `curve.csv.last`，下次充电重新开始，历史不丢。
- 文件上限 4000 行（约 2 小时），超出自动滚动保留 3500 行。



### v1.11.4 · 修「未进私有快充档」误判
- 用 USB 测试仪实测：9.67V / 4.70A / 45.5W 时协议**已经是 VFCP**，
  但界面写着「未进私有快充档」，与实际协议矛盾（vivo VFCP 可在 9V 工作，11V/20V 才是高功率档）。
- 文案改为「低功率档（未上 11V/20V）」，只陈述档位事实，不再断言协议未进。



### v1.11.3 · 安装横幅版本号
- 安装脚本横幅原来写死 `v1.4.7`，现改为从 `module.prop` 读取，以后不会再落后。



### v1.11.1 · 修 SukiSU 误识别为 KernelSU
- SukiSU Nova（包名 com.sukisu.nova）之前被判成 `ksu`。现改为**包名优先**：
  `com.sukisu.nova` → SukiSU Nova、`com.sukisu.ultra` → SukiSU Ultra、其它 `com.sukisu.*` → SukiSU；
  再兜底 `ksud --version` 含 suki / manager-ci / Nova。
- 识别结果缓存 1 天（pm 调用较慢），避免 status 每次跑。
- 界面显示准确名称，VFCP 标签用对应色。

### v1.11.0 · 智能识别管理器
- 新增 `mgr_detect()`：运行时判断当前管理器（KernelSU / SukiSU / APatch / Magisk / 未知），
  status 输出 `mgr` 字段。
- WebUI 按管理器自动换「VFCP」标识配色（KSU 绿、SukiSU 青绿、APatch 蓝、Magisk 青），
  环境行显示管理器名称；**奶蛙主色不变**，只换标签。

### v1.10.14 · 修标题与环境行之间的大空白
- 根因：头像 52px 撑高了环境行，`align-items:flex-end` 把文字压到底部，标题下面出现约 38px 空白。
- 头像改为 `position:absolute` 贴环境行右侧底部，不再参与行高；文字行高度回到 ~15px，紧贴标题下沿。

### v1.10.13 · 标题与信息行贴紧
- 标题行去掉底部留白（margin-bottom:0）、行高收到 1.05/h1 1.1，环境行顶部留白归零，
  让「满血充电」文字下沿直接贴住「KernelSU · …」上沿。

### v1.10.12 · 回退标题位置
- 撤销 v1.10.11 的「标题下移」：标题回到最上方，环境行在其下，头像仍与环境行底部对齐，
  徽章仍在背景行右侧。

### v1.10.11 · 标题下移
- 结构改为：环境行（KernelSU · 版本 · 延迟）在最上 → 标题行（满血充电 VFCP + 头像）→ 背景行（+ 未充电徽章）。
- 头像与标题行底部对齐，标题不再单独悬在顶部。

### v1.10.10 · 头像底部对齐
- 环境行改为 `align-items:flex-end`，头像底部与环境文字底部对齐（此前是垂直居中）。

### v1.10.9 · 头像改与环境行对齐
- 头像从标题行移到「KernelSU · 版本 · 延迟 · 看门狗」那一行右侧，垂直居中；
  标题行只留名称/协议/状态点，「未充电」徽章仍在背景行右侧。

### v1.10.8 · 头像/徽章改分两行对齐
- 头像移入标题行（与「满血充电」同一行垂直居中）；「未充电」徽章移到底部背景行（与「背景」按钮同一行、靠右）。
- 环境信息行统一 15px 内边距，三行左右边缘都在同一条线上。

### v1.10.7 · 头部与卡片内容对齐
- 上一版把头像/徽章贴到了卡片外沿，比卡片内文字更靠右 15px，看着更歪。
- 现在 header 与「背景」行都加 15px 内边距（等于卡片 padding），头像、徽章、卡片内文字右边缘成一条竖线；
  头像与徽章同宽（56px）居中，左右边缘也对齐。

### v1.10.6 · 恢复原厂全量重置 + 头部对齐
- **恢复原厂现在重置全部参数**：原先只清 fcc/cc/iin/vin/cv/term，温度保护/电量上限/看门狗间隔仍是旧值。
  现同时回到默认 45℃ / 100% / 2s / 智能关 / 场景原厂，并清空降额、档位重试、钳制记忆等运行期状态。
- 头像、状态徽章与「背景」按钮行右边缘统一对齐。

### v1.10.5 · 滑块填充与日志高度
- **修滑块「少一块」**：填充比例原先用 `SLIDERS` 里的常量上限（cc=6000）算，
  而元素实际 max 被同步成动态值（本机 4000），所以 4.0A 只填到 2/3。现按 `inp.max` 计算，
  上限变化后立即重绘全部滑块。
- **日志高度兜底**：JS 强制 163px（约 10 行），不依赖 CSS 是否被缓存；标题右侧显示「N 行 · 可上下滑」。
- **界面显示模块版本**：`KernelSU · v1.10.5 · xxx ms`，刷新后一眼确认是不是新版。

### v1.10.4 · 二级页头部紧凑布局
- 「‹ 返回」和标题改为并排（不再 space-between 贴两边隔老远），「复制CSV」margin-left:auto 靠右；
  全屏图页头同样紧凑。

### v1.10.3 · 三处体验修复
- **节点表单位显示**：电池侧恒流/输入限流改显 mA，输入电压上限/截止电压改显 mV，
  不再出现 3500000 这种 µA 原文。
- **参数滑块跟手**：`touch-action:pan-y` 消除水平拖动与页面滚动手势预测的打架，拖动顺滑。
- **日志固定高度**：面板恒定显示 10 行高度（内容少也占满），多了上下平滑滑动。

### v1.10.2 · 日志平滑滑动
- 日志面板滚动升级为顺滑滑动：手指按住跟手、松手惯性、自动贴底平滑滑下去，
  翻历史时无滚动条突兀感（区别于默认的硬滚动）。

### v1.10.1 · 统计图横屏
- 点开全屏大图时请求横屏（webview 支持即生效），退出还原。
- 横屏下统计页宽度放宽到 920px、全屏图高度按 62vh 自适应、摘要扩展为一行 8 格。
- 旋转/尺寸变化自动重绘，不会出现拉伸变形。（若 KsuWebUI 锁竖屏，则只能在本应用设置里放开）

### v1.10.0 · 统计页 2.0：双口径功率 + 录制/基线 + 效率
- **双口径功率**：同一时间轴画「输入功率」(ibus×chgv，实线) 与「电池功率」(vbat×ibat，虚线)，
  附充电效率曲线（电池/输入 %）。跟 Scene 对比一目了然——口径不同，不是数据不准。
- **开始/停止录制**：`▶ 开始录制`（清空重录）→ `⏹ 停止`（冻结保存），手动框定一段数据。
- **基线对比**：`存为基线` 把当前曲线存下来，下次录制的图叠加灰色参考线；`清基线` 删除。
- **统计项扩容到 8 格**：峰值输入/峰值电池/录制时长/总能量 Wh/平均功率/平均效率/充入%/最高温。
- **点卡片开全屏**：功率、效率、温度三张图都可点开 300px 大图，返回关闭。
- CSV 升级为 6 列：t, 输入W, 电池W, 温度, SOC, 效率%。
- 后端 `bwp` 字段改为真实电池侧功率（vbat×ibat），不再复制输入侧值。

### v1.9.9 · WebUI 延迟大降 + 日志面板可滚动
- **探测结果缓存 60 秒**：之前每次 status 都是一次独立短命进程、每次都要重新探测
  15~20 个候选节点与 DT，WebUI 每 1.5s 一次查询全在陪葬（实测延迟 1283ms）。
  现在 status/brief/report/feedback 直接 source 探测缓存；「充电节点」面板仍强制新鲜探测。
- **日志面板升级**：默认展开、可见即每 5 秒自动刷新、高度 340px 可滚动（跟手惯性滚动），
  贴底时新行自动跟滚，往上翻历史时不打断。

### v1.9.8 · 日志详细化（心跳快照 + 上限放宽）
- **心跳快照**：充电时每 60 秒记一行完整状态，排障能看到全过程：
  `心跳: SOC76% 入9.00V/2A 21W | 电4.38V/2.84A 电池42.4℃/IC44.1℃ | fcc=8400 fast=0`
  不再只有事件没有过程。
- 日志上限 200KB/600 行 → **1MB/3000 行**（详细模式跑一天也能完整保留）。
- 关键事件补上下文：掉档/降流日志带上 SOC 与电池温度。
- 拔线时清心跳时间戳，下次插线立即开始心拍。

### v1.9.7 · 发送按钮最后才显示
- 反馈区初始只有「生成反馈信息」；点它生成成功后，「复制全部」和「发送」一并出现，「发送」在最后。
- 符合"先看内容 → 再发送"的流程。

### v1.9.6 · 反馈按钮顺序调整
- 反馈区顺序改为：`生成反馈信息` → `复制全部`（有内容才显示）→ **`发送`**（primary 压轴）。
- 点「发送」照旧：自动跳邮箱预填，被系统限制则降级分享面板。

### v1.9.5 · 修复反馈区按钮丢失 + 重排发送按钮
- **按钮丢失**：反馈区只有「生成反馈信息」和「复制全部」，「一键反馈（发邮件）」在之前合并时被整段覆盖吞掉，
  页面压根没有发信入口（所以点了只显示"已复制"）。现恢复。
- 按钮重排：`生成反馈信息`（查看内容）/ `发送`（primary 高亮，调起邮件 App，被限制时降级分享面板）/
  `复制全部`（有内容才显示）。「发送」就是原来的发邮件按钮，文案直接按用户习惯命名。

### v1.9.4 · 修"检查后又跳不出邮箱"（后台启动限制）
- **根因2**：`am start` 被 vivo 后台 Activity 启动限制拦截时，输出形如
  `Starting: Intent{...}` + `Warning: Activity not started, ...`——**仍含 Starting**，
  v1.9.3 的判据只认 Starting，于是又一次假成功。
- `am_start()` 新增拦截模式：`not started` / `Background…blocked` 等警告同样判失败。
- 新增**系统分享面板兜底**：三条直跳都失败时发 `ACTION_CHOOSER`（系统 UI 呈现，后台限制拦不到），
  正文已带上，用户选任意 App 即可发送；`MAILWHO=chooser`，前端单独提示。
- 单测三种拦截输出均正确判失败；回归 20/20。

### v1.9.3 · 修一键反馈“不跳邮箱”
- **根因**：`am start` 的退出码不可靠——组件不存在或被系统拦截时很多 ROM 仍返回 0，
  之前 `&& OK=1` 会假成功，界面提示“已打开邮件”但实际没弹。
- 新增 `am_start()`：检查输出含 `Starting` 且不含 `Error/Exception/not found`；静默失败（退出码 0 无输出）也判失败。
- 输出新增 `MAILWHO`（mailto/qqmail/vivo/none），前端分三种提示：已打开 / 没装邮件 App（建议用「复制全部」）/ 调起失败。
- 回归 20/20；am_start 判据单测三种场景通过。

### v1.9.2 · 符号修正 + 看门狗再提速
- **修 UI 电流 1000 倍显示窗口**：`ampOf` 旧兜底会把 <20mA 的涓流/满电维护电流放大 1000 倍
  （5mA 显示成 5A）。后端 `batt_ua_src` 已保证输出 µA，UI 现在固定 ÷1e6；`voltOf` 同理。
- **修 `ma_of` 漏放负号**：归一化现在把负读数视为异常归 0，不再输出负值污染状态。
- `adp_max` 复用 `read_all` 已读的适配器功率，预设/档位判定不再每轮重复读节点。
- 看门狗每轮的 5 次 `date` 统一复用轮首 tick（少 5 fork/轮）。
- `debug_main_sm` 并入批量 `grep -H`（再省 1 fork/轮）。
- 实测 `status` 10 次总耗时 **5639ms → 5174ms**（约 -8%），输出逐字节一致；回归 20/20。

### v1.9.1 · 时序与统计精修
- 自适应看门狗从第一轮就遵循用户设置的 `interval`，不再先按 2 秒跑几轮。
- 会话“已充 mAh”改用真实经过时间积分（含重握手/降档耗时），不再按目标 sleep 间隔估算。
- 档位优先重握手后立即重新注入，不必再等下一轮。
- 手动“应用/切预设”会清空档位重试计数，方便用户主动再试一次。
- 现有 20 项回归全绿，status 字段与 v1.9.0 一致。

### v1.9.0 · 档位优先 + 全量优化（A+B+C）
- **11V/20V 档位优先**：原装头卡在 9V（120W 头卡 11V）时，先把 vin/iin 顶到充电器能力，
  再做**有限次（每次插线最多 2 次、间隔 ≥20s）**重握手争取私有高压档；插线 15s 内、满电维护、
  加速中、临温度墙时不尝试。解决"原装头也只跑 9V 上不了功率"。
- **拔线 5 秒宽限**：重协商瞬间离线不再清降额/停加速。
- **满电维护退出基线跟随充电器**（原来写死 13.4V，120W 头退出后回不到 20V）。
- **fcc 钳制记忆 + 连败 2 次放弃**（与 iin 同待遇）。
- **自动加速加握手门**：PD 头（handshake=0 且 <10V）不再脉冲寄存器。
- **read_all 批量读取**：~25 次 cat 合并为 1 次 grep -H；status/看门狗显著省 fork。
- **自适应看门狗间隔**：功率稳定且远离温度墙 2s→4s（上限 8s），掉档/临墙收回；累计电量按实际间隔算。
- **status 新增 bind 字段**：当前电流被哪顶帽子压着（软启动/降额/驱动/温度/阶梯），界面显示「限:xx」。
- **二级页加「复制CSV」**：导出 t_s,pw_w,temp_c,soc_pct，方便群里发数据。
- **自带 selftest.sh**：20 项回归（护栏/阶梯/软启动/降额/死节点/充电器分档/协议/满电/bind/档位优先/互斥），
  只跑假节点树；合并并行版本后先跑它再发。

### v1.8.5 · 逻辑加固与开销优化
- **看门狗真互斥**：`wd_start` 用 `mkdir` 原子锁，并发 start（WebUI 重启 + 开机守护同时触发）只会起一个循环；
  锁超过 15 秒视为残留自动清理；`wd_stop` / `_loop` 退出都会释放。实测并发 start 只产生 1 个 `_loop`。
- **轻量命令跳过全量探测**：`alive / bst / log / watch` 不再跑 `probe_nodes`（约 20 次 fork）。
  开机守护每 15 秒调一次 `alive`，实测 0.21s → 0.05s。
- **复用读数**：`soc_cap / bst_fcc_target / proto_detect` 优先用 `read_all` 已读到的电压/电流，
  不再重复读 sysfs；`status` 输出与旧版逐字节一致（回归通过）。
- **无谓断充去掉**：`booststop` 只有在真有过加速或崩溃残留时才做 `disable_charge` 重握手；
  平时点「停止还原」不再白白掉一次功率（实测 1.32s → 0.36s）。

### v1.8.4 · 自动跳过"死节点"
- 新增 `pick_node()`：`cc / iin / vin` 不再只看"节点存在"，而是优先选**读得到有效值**的那个。
  有些机型 `primary_chg/input_current_limit` 存在但恒读 0，写了也白写（就是"钳制到 0mA"的来源），
  现在会自动跳到 `usb/input_current_limit` 之类的有效节点。
- 反馈面板日志从 20 行提到 40 行，能看到更多上下文。

### v1.8.3 · iin 失败处理 + 反馈排版
- **不再把回读 0 当成有效钳制值**：之前驱动把 `input_current_limit` 清零时，会记成"按 0mA"，状态错乱。
  现在只有回读 ≥500mA 才记录。
- **连续失败两次后本次充电不再写该节点**，日志改为「注入 iin 不可用（回读 0，本次充电不再写该节点）」，
  不再每 60 秒重复无效写入。
- 插线时清理失败计数，下次充电重新尝试。
- 反馈面板：日志末行与「===== 结束 =====」之间补换行，不再粘在一起。

### v1.8.2 · 修模式不高亮 / 场景显示英文
- **模式切换后不高亮**：v1.8.0 起 `cc / iin / vin` 会按充电器能力自动封顶（如 90W 头 vin 由 20000 变 12000），
  而前端仍拿预设里的硬编码值逐字段比对，**永远对不上**。改为只比 `fcc`（±200mA 容差）。
- **场景显示 `custom`**：`SCENE_NAME` 缺 `custom` 键，手动点预设后直接显示英文。已补为「自定义」。
- 模式行标题改为每秒刷新，并常显当前模式：`DT 上限 15.6A · 阶梯 11.9A · 满血`；无匹配时显示「自定义」。

### v1.8.1 · 骁龙机型支持
- 实测 vivo 骁龙机型（`pineapple` / SM8650）：`vfcs_class/fchg_fcc_ma` 存在且 root 可写，
  `vfcs-cp-0/1` 双电荷泵齐全，DT `/soc/vfcs/` 结构与天玑机一致 —— **vivo 没换充电栈，只换了 CPU**。
- 新增高通节点候选：`battery/charge_control_limit`（电池侧限流）、`charge_control_limit_max`、
  `pc_port/input_current_limit`（这类机器没有 `primary_chg`）。
- **cc 自动写入加闸**：当 cc 节点是 `charge_control_limit`（只有 2.4A）时，预设不再自动设 cc，
  避免把功率压死；天玑机行为不变。

### v1.8.0 · 按充电器能力自适应（90W / 120W 分开处理）
- **发现关键错配**：90W 头（V9082）最高只有 **11V⎓8.2A**，根本不支持 20V；
  而预设写死 `vin=20000`、`iin=6000`，插 90W 头时会以 20V 上限去协商 → 对不上就掉回 9V⎓2A（22W）。
- 新增 `vin_cap()` / `iin_cap()`：按 `adapter_power_max` 分档
  - ≥100（120W 头）→ vin 21000 / iin 6000
  - 80–99（90W 头）→ vin **12000** / iin **8500**
  - 其它 → vin 9000 / iin 5000
- 预设与场景的 `vin` / `iin` 全部改成跟随充电器，不再写死。
- 输入电压/限流写入前按能力封顶，避免"请求 20V 但头只有 11V"。

### v1.7.7 · 9V 档封顶 + 场景/模式不再双高亮 + 未进私有档提示
- **9V 请求封顶**：9V 通路电池侧电流约等于输入电流×2，之前按 ×4/3 放宽后在高电量仍报 15.6A，
  远超输入能力。现按 `输入限流×2`（默认 12000mA）封顶。
- **场景与模式互斥**：手动点预设会把场景标为 `custom`，此时只有模式高亮；选场景则只有场景高亮，
  不再出现「满血 + 游戏」同时发亮。
- **未进私有快充档提示**：输入电压 <10.5V 且适配器标称 ≥60W 时，功率卡提示「未进私有快充档」，
  直接告诉用户该查线材/端口，而不是让 DCP 之类的错标签误导。

### v1.7.6 · 协议标签纠正 + 反馈信息完整 + iin 自适应
- **修协议误标（误导排障）**：旧逻辑拿 `usb_type` 的静态能力串判协议，而这台机器永远是
  `[Unknown]SDPDCPCDP`，于是任何非 20V 状态都被标成 `DCP`——9V/2.4A 明明在走 PD，却显示 DCP。
  现在只报**事实档位**（5V/9V/11V/20V），只有真上到 11V 以上才标 `VFCP`。
- **修反馈信息只剩「结束」一行**：部分 WebUI 桥接会把长输出截断成最后一段。
  UI 改为分两次小请求拼装（新增 `cbctl brief` 短摘要 + `log 20`），不再依赖单次长输出。
- **iin 自适应**：驱动钳制 `input_current_limit` 时，记下实际可接受值，本次会话不再反复撞墙
  （之前每 60 秒刷一条"注入 iin 失败"且无效）。

### v1.7.5 · 掉档/回升基准分离 + 单位判定回退 + 彻底去 eval
- **会话峰值与掉档基准拆分**：原先 `peak` 一个变量同时承担「会话真实峰值」（回升门槛、日志显示）和「掉档检测基准」两个职责，掉档降流后 `peak=$st_pw` 会把真实峰值一起压低——若功率长期卡在 15W 以下，回升门槛 `peak>=15000` 会永久不成立，回升失效；日志里的"峰值"也被误导。现拆成 `peak`（会话峰值，只升不降）与 `pbase`（掉档基准，掉档后重置），掉档检测用 `pbase`、回升与日志用 `peak`，两者不再互相污染。
- **单位判定增加回退**：`unit_probe` 原先只试 `*_max` 等兄弟节点，`input_voltage_limit` / `input_current_limit` 这类 limit 节点通常没有 `*_max`，只能退回当前值，读不到（0）时会把 µV/µA 体系误判成 mV/mA。现增加「同目录恒流上限节点」回退（单位体系全局一致），电压/电流 limit 节点也能稳定判定单位。
- **彻底移除 eval**：`load_cfg` 与 `set` 命令此前仍用 `eval "cfg_$k=\$v"` 动态赋值，现全部改为 case 显式赋值，配置文件里任何带 shell 元字符的值都无法再被执行，达到 CHANGELOG 之前宣称的「绝不 eval」。

### v1.7.4 · 入口可见性 + 介绍
- 主卡底部统计条改成**按钮样式**，右侧常驻「查看统计 ›」，不再需要用户瞎点。
- README 增加「它是什么 / 能干什么 / 两个容易错过的入口」介绍。

### v1.7.3 · 文档统一
- 更新日志顶部说明：**v1.1.0 起所有版本均为同一作者（鱼鱼）**，中途的 v1.4.8 / v1.5.9 / v1.6.0 是并行迭代，不是两条产品线。
- 去掉"外部改版"之类会引起误解的措辞。

### v1.7.2 · 详情曲线持久化
- 二级页的功率/温度曲线存 `localStorage`（每 10 个点落盘一次，切后台/关页面也会存）。
- 重新打开 WebUI 直接恢复上次曲线，最多保留 480 点（约 12 分钟）。

### v1.7.1 · 二级页「充电统计」
- 主卡底部那行「峰值 · 时长 · 已充」改成可点，进入**全屏二级页**。
- 二级页内容：四项摘要（峰值/时长/已充 mAh/最高温）+ **功率/时间**大图 + **温度/时间**大图。
- 详情曲线单独存 480 点（约 12 分钟），比首页的 120 点曲线更长。
- 返回按钮回主界面。

### v1.7.0 · 场景系统（类 Scene）
- **五个内置场景**：日常（智能档）、游戏（满血 + 关温控投票 + 50℃）、夜间（4A / 80% / 40℃）、极速（满血 / 90% / 43℃）、原厂（交回）。
- **自动切换**：23:00–7:00 自动进「夜间」；电池 ≥43℃ 时从游戏/极速退回「日常」。
- CLI：`cbctl scene`（查看）、`cbctl scene night`（切换）、`cbctl scene auto on|off`。
- WebUI 新增「场景」卡片（模式卡下面），当前场景高亮，带自动切换开关。
- 配置新增 `scene` / `scene_auto` 键，已加入白名单解析。

### v1.6.1 · 曲线点按查看
- **点一下功率曲线**，在该点弹出气泡，同时显示 **功率 / 温度 / 电量** 三个值，并画出竖向参考线；
- 再点同一点取消；曲线右侧空间不够时气泡自动翻到左边；
- 配合已有的温度（暖橙）和电量（橄榄绿）虚线，可以直接看出「哪个点开始升温、功率掉到多少」。

### v1.6.0 · 干跑模式 + 会话统计 + 协议识别
- **干跑模式**：`CB_DRYRUN=1` 时把所有 `/sys`、`/proc` 读写重定向到镜像目录，可在 PC / 无 root 环境回归测试护栏 / 阶梯 / 看门狗 / 高压加速等所有逻辑分支；配套 `dryrun-init.sh` 一键生成 mock sysfs 树（用法见脚本头注释）。
- **启用协议识别**：`proto_detect` 接入状态输出，WebUI 输入电压行现在能显示 VFCP / PD / PD·PPS / DCP。
- **充电会话统计**：新增峰值功率 / 充电时长 / 累计电量（mAh），WebUI 曲线下方常驻显示，拔线后保留上次会话。
- **曲线叠加温度/电量**：功率主曲线外加温度（暖橙虚线）与电量（橄榄绿虚线）辅助线，一眼看出「升温↔降功率」关联。
- **曲线持久化**：最近 120 点存 `localStorage`，刷新 / 切后台重开秒恢复。
- **反馈文件改私有**：一键反馈的落盘从 `/sdcard/Download` 改到模块私有目录，不再把节点路径明文留在公共下载目录。
- 顺手修：`bst_stop` 里 stm32 遥测改为用运行时解析的类目录，不再硬编码 `/sys/class/stm32_debug`。

### v1.5.9 · 代码修复与安全加固
- **修 `put_ma`/`put_mv` 单位误判**（严重）：原来用节点「当前值」判断 µA/mA 体系，节点读到 0（拔线后 / 首次写入前 / 被驱动重置）时会把 µA 体系误判成 mA，导致往 µA 节点写 6000（=6mA）而不是 6A，注入失效。改为优先读 `*_max` 上限节点（稳定非零）判定体系。
- **`load_cfg` 去 eval 化**：config 解析改成白名单键，未知键直接忽略，不再 `eval` 成 shell 执行（防手改配置注入）。
- **普通充电 IC 温度护栏解耦**：新增 `ic_stop`（默认 72℃），不再复用高压加速的 `bst_it_stop`，改高压加速阈值不再连带改普通充电保护线。
- **预设取整抽函数**：新增 `pct_ma()`，与 WebUI `presetFill` 的 `Math.floor(d*pct/100/100)*100` 严格同规则并加注释，消除 `/10000*100` 的隐晦写法。
- **卸载兜底路径自适应**：`uninstall.sh` 里 cbctl 缺位时按 `/sys/class/power_supply/*/` 实际名字找节点，不再写死 `primary_chg`，避免还原到错误路径残留。
- **DT 属性支持 u16**：`dt_u32` 兼容 2 字节大端属性，个别机型不再静默降级 12000mA。
- **删冗余文件**：移除从未生效的 `webroot/app.js`、`webroot/style.css`（内联版已自包含，外链被 `__CHARGEBOOST_UI__` 拦截从不执行），减包体积并消除双份维护不同步隐患。
- `service.sh` 守护注释修正为「每 15 秒」（代码本就是 15s，仅注释笔误）。

### v1.5.8 · 机型验证更新
- vivo **X200 Pro**、**X200s** 实机验证通过（用户反馈正常使用），兼容表标记为「已实测」。
- 目前已实测机型：X300 Pro、X200 Pro、X200s。

### v1.5.6 · 一键反馈改成直接发邮件
- 新增 `cbctl feedback`：生成报告文件到 `Download/DSH-Go/chargeboost-feedback.txt`，并用 `am start` 调起邮件 App 预填收件人 / 主题 / 正文。
- WebUI 反馈区改成两个按钮：【生成诊断信息】（面板内预览+复制）、【一键反馈（发邮件）】。
- 调起失败时自动退回「复制全部」流程。

### v1.5.4 · 一键反馈
- 新增 `cbctl report`：把机型、模块版本、适配结论、当前状态、配置、节点路径、最近 60 行日志打成一段文本。
- WebUI 反馈区加【一键生成反馈信息】+【复制全部】，直接粘到邮件里即可。

### v1.5.3 · 反馈通道
- README 增加「反馈与建议」章节，说明邮件要带哪些信息。
- 安装日志打印反馈邮箱。
- WebUI 底部常驻一行反馈邮箱。

### v1.5.1 · 使用须知与免责声明
- README 增加「使用须知与免责声明」：散热要求、温度保护、电池寿命、异常处置、免责条款。
- 安装日志打印散热与免责提示。
- WebUI 顶部加可关闭提示条（记在 `localStorage`，点一次「知道了」不再出现）。

### v1.5.0 · 合并 v1.4.8a
- **软启动顺序修正**：`plug_soft` 原来写在 `smart_target` 之前，智能档会用满额覆盖掉 6A 限速——
  等于智能档插线瞬间顶满，正是当初要防的事。现移到 smart 计算之后（三种模式都生效）。
- **卸载脚本类目录自适应**：不再写死 `/sys/class/cms_class`，按 `cms*` 实际名字找，并去掉不存在的 `scene_disable`。
- 保留 v1.4.9 的温度拆阈值、回升不覆盖峰值。

### v1.4.9 · 合并 v1.4.8 的两个修复（同一作者的另一版迭代）
- **温度护栏拆阈值**：电池用 `temp_stop`（默认 45℃）、充电 IC 用 `bst_it_stop`（默认 72℃）。
  之前取 `max()` 共用 45℃ 是错的——IC 常态 43–46℃，会让满血档一插线就被自己拦下。
- **降流回升不再覆盖会话峰值**：`peak` 是掉档检测基准，回升时保留；日志改限频记录。
- 预设精度保持取整百（10100），与 WebUI 高亮计算一致（并行版改成 10140 会让按钮不高亮）。
- 协议识别保持关闭（`proto_detect` 不参与状态输出）。

### v1.4.7 · 合并同线并行改动
- **温度护栏取严**：电池温度与充电 IC 温度取最大值，任一到阈值就交回系统（原来只看电池）。
- **降流回升**：功率稳定回到峰值 80% 以上、且距上次 ≥30 秒时，把降额放宽 5%（不用拔插才恢复）；智能档按 `smart_target` 收口。
- **驱动钳制可记录**：`put_ma/put_mv` 回读偏差超容差返回 2，上层能记日志；加了 60 秒限频，避免刷屏。
- **配置兜底**：`load_cfg` 钳制 `temp_stop`(35–55) 与 `soc_stop`(1–100)，防手改配置文件绕过护栏。
- 版本字符串统一刷新（WebUI / 安装横幅 / cbctl 头）。

### v1.4.6 · 代码审查修 5 个问题
- **智能档绕过降额**（严重）：掉档降流后，智能档会把额度重新算回高位，锯齿会复发。调整为先算智能目标、再套降额。
- `status` 的 `cfg` 缺 `smart` 字段：界面永远点不亮「智能」，且智能模式下「满血」也显示选中。
- 智能档按钮文字被预设刷新逻辑覆盖成 `90W`，改为 `自适应`。
- `restore`（恢复原厂）不清 `smart` 标记，之后重新启用仍是智能模式。
- 移除协议识别的状态输出（此前跟 1.4.3–1.4.5 一起混进了包）。

### v1.4.5 · 新增「智能档」
- 预设多一档 **智能**：额度 = SOC 阶梯 × 电池温度系数，不需要手填百分比。
- 温度系数：<38℃ 100%、38–41℃ 85%、41–44℃ 70%、≥44℃ 50%。
- 满血/均衡/冷静不受温度系数影响（保持原行为）。
- 界面「模式」右上显示 `· 智能 xx.xA`，能直接看到当前给的额度。

### v1.4.4 · 掉档改成降流（关键修复）
- 掉档不再「写 dtmax → 再写目标」（这等于主动制造一次重新握手），改为**把本会话上限降 15% 后重试**。
- 降额结果存 `eff.fcc`，本次插线内持续生效；拔线清空；用户手动「应用/切预设」也会清空（视为明确意图）。
- 最低降到 4000mA，不再往下压。
- 对应现象：功率 60W ↔ 0W 反复锯齿。

### v1.4.3 · 掉档补注入加冷却
- 功率掉档补注入加 **60 秒冷却**：避免「补注入 → 重新握手 → 再掉档」的死循环（功率锯齿）。
- 触发冷却时日志写 `60 秒内已补过，跳过本次`，方便判断锯齿是不是模块造成的。

### v1.4.1（2026-12-01）· 修黑块
- 修 `alpha:false` 画布在浅色主题下渲染成一整块黑色的问题：绘制前先铺卡片底色。
- 其余同 v1.4.0。

### v1.4.0 · 滑动卡顿优化
- 背景渐变整体搬进固定定位的 `.bglayer` 合成层（`translateZ(0)` + `contain:strict`），
  滚动时不再重绘整屏渐变。
- 卡片加 `content-visibility:auto` + `contain-intrinsic-size`，离屏卡片跳过渲染。
- 轮询 1s → 1.5s；**滚动中与切后台时暂停**，松手 0.5 秒后恢复。
- 渲染合并进 `requestAnimationFrame`；曲线 canvas 用不透明 + `desynchronized`，DPR 封顶 2。
- 阴影减弱、底栏独立合成层。

### v1.3.9 · 字体
- 字体栈加入 `vivo Sans / vivo Sans SC`（OriginOS 系统自带，不内嵌字体文件）。

### v1.3.8 · 跟随作者 v1.1.4 的滚动修复
- 去掉 `backdrop-filter`、`background-attachment:fixed`、`mix-blend-mode`，卡片加 `contain:paint`。
- 背景改为固定定位图层，仍然铺满，但不再整块重绘。

### v1.3.7 · 分区顺序
- 调整为：一、开关 → 二、高压加速 → 三、参数 → 四、充电节点 → 五、运行日志 → 六、诊断。
- 高压加速说明改成「按 SOC 阶梯 + 软启动」（旧文案还写着 9V 16A）。

### v1.3.6 · 分区序号
- 参数 / 开关 / 高压加速 / 充电节点 / 运行日志 / 诊断 加中文序号。

### v1.3.5 · 阶梯可见
- 标题下显示 `DT 上限 15.6A · 阶梯 13.3A`，能直接看到当前电量给的额度。

### v1.3.4 · 背景铺满 + 第二张背景
- 背景改 `cover` 铺满（不再是顶部小水印）。
- 新增「受难」背景，共四档：奶蛙 / 受难 / 奶油 / 无。

### v1.3.3 · 右上角头像 + 背景可选
- 头像改成右上角圆形奶蛙。
- 背景支持切换，选择记在 `localStorage`。

### v1.3.2 · 奶蛙配色
- 改成奶油黄 + 奶黄油 + 橄榄绿（之前误做成绿色）。
- 青蛙头像内联进页面（base64 webp）。

### v1.3.1 · 第一版奶蛙界面
- WebUI 从深色 HUD 换成奶白底。

### v1.3.0 · 合并作者 v1.1.3 的充电策略
- **SOC 阶梯**：按 DT 上限的比例算（100/85/75/58/42/25/17%），不再是固定 12A/16A。
- **插线软启动**：前 10 秒压到 6A，窗口内不写 cc/iin/vin，避免把 20V 握手打回 9V。
- **熄屏常驻**：看门狗 / 加速子进程 / 开机守护都加 `oom_score_adj=-1000`、`renice -20`、忽略 HUP。
- **掉档重握手**：掉回 9V 时 `disable_charge` 1→0，每次插线只做一次。
- **单电荷泵保护**：`fchg-ic-num=1` 时 9V 档封顶 58%。

### v1.2.0 · 通用化
- DT 上限改为 `find` 全树搜索并缓存，不再写死层级。
- 类目录按 `/sys/class` 实际名字解析（`vfcs*` / `cms*` / `stm32*`）。
- 节点候选加宽（`primary_chg` / `charger` / `main` / `mtk_charger` / `battery`），
  最后再全目录扫同名属性。
- 新增适配等级 `ok / partial / none`，未完全适配时默认关闭自动加速。

### v1.1.0 · X300 Pro 适配（首个二改版）
- **DT 路径**：`devicetree/base/soc/vfcs/` → 读到 **15600mA**（旧路径不存在，原来只能按 12000 跑）。
- **电池恒流上限**：读 `constant_charge_current_max` = 4000mA（原来按 12000 写，必被钳制）。
- **修电池电流恒 0**：Android sh 把 `${v%%|*}` 里的 `|` 当交替符，整串被吃掉；改用空格分隔。
- **修满电维护单位错**：往 µA 节点写 `2000`（实际 2mA），改走 `put_ma/put_mv`。
- **修加速完成后不能二次触发**：`done` 状态被误判为运行中。
- **`chg_opt` 安全写**：只改已存在的键，未知字段原样保留。
- **删除 `scene_disable` 逻辑**：X300 Pro 没这个节点，`scene` 是投票串，整串覆盖会破坏投票。
- **在线判定重写**：本机充电时 `usb/online`、`primary_chg/online` 仍报 0，改用
  `status` / `ibus` / `fastchg_is_ok` / `req_ibus`。
- **新增遥测**：`fastchg_current_now`、`adapter_power(_max)`、`stm32_debug/req_ibus`、`vbus`。
- 署名：原作者 YG，二改 鱼鱼。

---

## 原版线（YG）

### v1.1.5 · 电池电流显示
- 电池电流与节点路径不再用 `uA|path` 字符串切割，改 `batt_probe` 直接写变量。

### v1.1.4 · WebUI 滚动重绘
- 移除 `background-attachment:fixed`、`backdrop-filter`、`mix-blend-mode`，卡片加 `contain:paint`。

### v1.1.3 · BMS 自适应阶梯
- 18V 档 ≤65% 12A / ≤75% 10A / ≤82% 9A / ≤88% 7A / ≤93% 5A / ≤97% 3A / >97% 2A。
- 普通注入路径也执行阶梯，92% 不再回到 12A。

### v1.1.0–1.1.2 · 低电量 100W+ / 熄屏常驻
- 低电量 12A 冲 100W+，70% 固定 6A 稳 50W，避免 20V→0W→10V。
- 熄屏常驻：`oom_score_adj=-1000`、`renice -20`、忽略 SIGHUP，守护间隔 30s→15s。
- 低电量还在 9V 时自动做一次 `disable_charge` 软重握手。

### v1.0.5 · 基础版
- iQOO Neo9 Pro（MT6989）适配，VFCP 申请额度、看门狗、高压加速、满电维护、WebUI 单文件内联。
