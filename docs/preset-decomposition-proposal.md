# 从「恢复文件名」到「内容可组合」：var 拆解换装方案

> 本文是**方案 / 交接文档**，不是已实现的功能。目的是把讨论确定的方向固化下来，供后续新项目继续做。当前仓库 `VAMVarRenameTool` 的代码不动。

## 1. 为什么换方向

本仓库最初的目标是整理 `.var` 文件命名错乱：以包内 `meta.json` 为准，把文件名恢复成 `{作者}.{包名}.{版本}.var`。

这条路推不下去，根因是格式层面的，不是实现层面的：

- `meta.json` 不含 version，版本号只能从残缺文件名里猜。
- 文件名决定物理层面是否重复，meta 决定逻辑层面是否重复，两个源头分离；大量对不上时重复占用很难控制。
- 创作者打包几乎没有约束（VaM 内置 Package Builder 也不要求 meta 与文件名对应），名字差异是长尾开放集合，只能靠人工累积例外表。
- Hub 上发布的包大致可信，乱的主要是私包；两域应分开看，但「猜版本」这件事在私包域无解。

近一两年 VPM / VPB / varManager 等管理工具在去重、筛选加载、依赖分析上已基本够用，继续投入「身份层」的边际收益不高。真正没被占住的痛点转移到了**内容的可组合性**：头发和服装在 VaM 里本来就是多个 item 的组合，UI 里散成一大堆条目，无法按部位自由换装。

## 2. 目标效果

在 VPM / VPB 基础上做，不重做管理器：

1. 把已有资源拆解，形成分级 preset。
2. 得到一个 scene 包（多数私包就是「一个包里一个角色」），拆出分级 preset：角色、hair、衣服、裤子、鞋子、妆容、身体本体等。
3. 游玩时先选满意的角色身体，再单独更换他的头发、衣服、裤子、鞋子。
4. 例：加载喜欢的作者发布的 scene，取出里面的角色，换上另一个角色的头发和衣服。

## 3. 决定做法的关键事实

1. **VaM 没有「一个发型」对象**。发型是若干独立 hair item 同时勾选的运行时状态，靠一个 `.vap` 预设记住「勾了哪几个、各自什么颜色」。头发 var 装的是多个 parts 加多个 presets。
2. **`.vap` 是 JSON 文本**，只保存配置与路径引用（`SELF:/...`、`包名:/...`），不保存二进制资源。删掉被引用的 var，预设即失效。
3. **VaM 1.21 起有 overlay preset**：`create new overlay preset` 只保存「非默认模型的那些项」，加载时不动其余部分。这是「换头发不动衣服」的官方机制，分级可组合不需要发明新格式。
4. **引擎原生有 11 个 Person preset family**：Appearance、Animation、Breast Physics、Clothing、General、Glute Physics、Hair、Morphs、Person Plugins、Pose、Skin。分级体系直接映射即可。
5. **scene JSON 里就写着答案**：Person 的 `geometry` 含 `character` / `clothing` / `hair` / `morphs`，其中 clothing、hair 是带 `id` 与 `enabled` 的列表。拆解有权威依据，不需要靠名字猜。
6. **应用必须是显式 merge / overlay 动作**。普通 appearance preset 会替换整个 Person；`Presets ARE NOT loaded when your scene loads`。
7. **CUA 头发不被 hair preset 保存**（需 CUAManager / Appearance Loader 兜底），但已有插件在把 CUA 头发转成 clothing item，可用原生 look 保存加载。
8. **Real Clothing 标志**（VaM 1.21）区分眼影之类「实现成服装项但不是衣服」的东西，妆容分类不能只看目录。
9. **离线 catalogue 不等于运行时 Person 状态**：VaM 才拥有 atoms、storables、morph 值、已选服装与材质状态，抽取要么在游戏内做，要么走实时 bridge 拿快照。

## 4. 拆解规则（按证据强度排序）

1. **atom 实挂状态**：`geometry.clothing` / `geometry.hair` / `geometry.morphs` 与相关 storables —— 权威，直接产出分级切片。
2. **作者自带的装配单**：包内已有的 hair / clothing `.vap`、Clothing Item Preset —— 权威。
3. **命名相似度** —— 只产出「候选组」，不做权威答案；必须保留多项并列的退路。

参考 VAM-PIP 的保守 styles 关系规则：要求 exact creator、package、大小写敏感的 folder、overlapping declared versions、以及 base filename 后接明确分隔符，且明确不猜哪个 fork 正确。

**纪律**：不要回到「必须给出唯一答案」的老路，那正是旧项目卡死的地方。

## 5. 分级体系

映射到 11 个原生 preset family，再按部位细分：tops、bras、panties and underwear、full outfits、bottoms、stockings、shoes、high heels、accessories 等。

注意「sections organize the display but never impose one-item equipment slots」：VaM 一个部位可以挂多件，分级浏览不要做成游戏式的单件装备槽。

「身体本体」= Morphs + Skin + Physics 组合；「妆容」需结合 Real Clothing 标志单独归类。

## 6. 架构

- **离线侧（VPM 类，游戏外）**：扫描 var → 解析 scene json → 生成分级 overlay preset 草案 + item 级 manifest 索引。
- **游戏内侧（VPB 类 BepInEx 插件）**：SQLite 索引、按需加载、gallery 按部位浏览；应用前按依赖闭包确保相关 var 已加载，再 merge / overlay 到当前 Person。
- 把 VPB 现有的「collapse package families to latest version」折叠轴从**版本**换成**部位 / 组**；它已有 tag inheritance、Pretty names、按需加载，扩到 item 级不违背现有模型。

同构参考：VAM-PIP 的 `offline catalogue + narrow live bridge`；varManager 的 `FormAnalysis + loadscene 插件`；VPM v0.4.17 的 VDS（Load all dependencies → Launch Scene）。应用动作的现成模板：Appearance Loader 的分类加载开关与 Hair Merge Load；varManager loadscene 的 Merge loading / Person targeting / Gender matching；UCM 的 Collection 与 VAM-PIP Person workspace 已在做跨角色转移。

## 7. 硬约束与风险

- **拆解不减容量**。preset 只存文本与路径，2TB 的瓶颈不靠这一步解决；减容靠「场景与角色分离 + 按需加载活跃集」，以及 VPB 的 scan whitelist。
- **依赖闭包**：`SELF:` 表示包内，非 `SELF:` 的外部引用必须保证对应包在，否则换装后缺件。
- **CUA / groom / Real Clothing** 三类例外需单独兜底；groom（用 brush 改发丝数、刘海形状）不能存进 preset，那本身是一个新的 hair item。
- **许可**：VPM 为 CC BY-NC-SA 4.0，VPB fork 自 var_browser；产物若要分发需先核实。
- 拆解产物应**只读、可逆、可重算**，不改原 var、不改游戏内既有文件。

## 8. 样例实证：`ShaoB.88号.1.var`

只读分析（未解压改动原文件），结果支持上面的判断：

- 816.61 MB，263 个条目，44 个 atom，**恰好 1 个 Person**（`MI YOUNG`）。
- `meta.json` 只声明 3 个外部依赖（MacGruber.Essentials.14、lv.MI_YOUNG.1、AcidBubbles.ColliderEditor.35），其余全塞在包内 —— 典型自包含大包。
- 体积构成：4 个 `.assetbundle` 共 543 MB，其中 `Custom/Assets/VAM环境场景/Environments/HTBS.assetbundle` 单个 **538 MB**；`.png` 43 个 253 MB；`.jpg` 38 个 57 MB。可换装相关的 `.vab` 仅约 16 MB，`.vmb/.vmi` 约 2.3 MB，`.vam` 15 个才 2.4 KB。
- `geometry.clothing` 有 10 件 `SELF:/Custom/Clothing/Female/...vam`，`geometry.hair` 有 5 件 `SELF:/Custom/Hair/Female/...vam`，全部 `enabled: true`。头发是 3 个 Ramsess rshair 部件 + ddaamm `long10 scalp` + VL_13 `Lashes_2.0` 拼出来的，跨作者组合。
- 场景里 73 个唯一资源路径引用，约 10 个为非 `SELF:` 外部 morph / assetbundle 引用。
- 7 个 `CustomUnityAsset` atom（CUA 兜底要覆盖）。

**结论**：90% 以上是环境与贴图，角色可换装切片其实很小；且分级信息完全现成，位于 `geometry` 里。这类包验证了「从 atom 实挂状态抽取」这条窄路径可行，也说明「场景与角色分离」本身就是最大的减容手段。

## 9. 第一版建议范围

只做离线窄路径：**读 scene json → manifest + 分级 overlay preset 草案**。不接 VPB/VPM、不做 UI、不改游戏内文件。

- 输入：这类「一个包里一个角色」的 scene var。
- 输出：`appearance` / `hair` / `clothing` / `morphs` / `skin` 各一份切片，overlay 语义；manifest 记录 `SELF:` 清单、外部包引用清单、部位归类与例外标记。
- 命名相似度自动成组、更细的服装分区、CUA 兜底放第二阶段。

先做有权威证据的部分，把「猜」留到最后且只当候选。

## 10. 关键来源

- VPB — VaM Package Browser: https://github.com/gicstin/VPB
- VPM — VaM Package Manager: https://github.com/gicstin/VPM
- VAM-PIP（Person workspace / 11 preset families / styles 规则）: https://github.com/ethanfel/VAM-PIP
- VAM-PIP External Person workspace: https://github.com/ethanfel/VAM-PIP/raw/refs/heads/main/docs/PERSON-WORKSPACE.md
- varManager Special Features（Scene Analysis / loadscene）: https://deepwiki.com/bustesoul/varManager/7-special-features-and-utilities
- BrowserAssist v1.18（Clothing Item Presets）: https://www.patreon.com/JayJayWon/posts/browserassist-v1-86093274
- Overlay presets（VaM 1.21）: https://clouddedicatedserver.virtamate.com/goto/post?id=93526
- VAR files, Appearance Presets and Clothing Presets: https://hub.virtamate.com/threads/var-files-appearance-presets-and-clothing-presets.52480/
- Appearance Loader: https://hub.virtamate.com/resources/appearance-loader.18684/
- UCM — UnknownPeasant's Collection Manager: https://www.patreon.com/UnknownPeasant/posts/unknownpeasants-169612419
- Hair Presets（CUA 头发不被保存）: https://vamjapan.com?p=693/
- About CUA items（CUA 转 clothing）: https://www.patreon.com/paledriver/posts/about-cua-items-159989206
- Wiki Article 08. File Types and Presets: https://hub.virtamate.com/threads/08-file-types-and-presets.55029/
- Publish look with Hairstyle preset: https://clouddedicatedserver.virtamate.com/goto/post?id=232388
- Hairstyle Creation Guide & Tips: https://hub.virtamate.com/resources/hairstyle-creation-guide-tips.423/
- How to avoid duplicates in different .var Files?: https://hub.virtamate.com/threads/how-to-avoid-duplicates-in-different-var-files.11257/
- Multi same entries in "Hair": https://clouddedicatedserver.virtamate.com/threads/multi-same-entries-in-hair-cause-of-identical-contents-in-different-var.33037/
- Additional dependencies occur during packaging: https://clouddedicatedserver.virtamate.com/threads/additional-dependencies-occur-during-packaging.68998/post-208925
- BrowserAssist Free（Appearance Preset Extractor / Real Clothing）: https://hub.virtamate.com/threads/browserassist-free.23102/post-162835
