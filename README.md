# 石墨炔（Graphdiyne）：首个由化学偶联合成的非天然二维全碳同素异形体

- 日期 / date: 2026-12-11 13:17 (Asia/Shanghai)
- 学科 / field: Chemistry（化学奖轨道 / Chemistry Prize track）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

> 诚实边界：本仓库记录的是一个「本年度有望获得诺贝尔奖」的**选题调研**。「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`Topic.lean` 中的 `sorry` 不代表已完成证明。

## 研究背景

碳材料家族长期由少数几种同素异形体占据：天然的石墨（sp²）与金刚石（sp³），以及人工合成的富勒烯（sp²，1996 年诺贝尔化学奖）、碳纳米管（sp²）与石墨烯（sp²，2010 年诺贝尔物理学奖，海姆与诺沃肖洛夫）。这些材料几乎都建立在单一杂化态之上，而化学家一直希望得到同时含有 sp 与 sp² 杂化、可由化学方法定向构筑的全碳二维网络。

2010 年，中国科学院化学研究所有机固体院重点实验室（北京分子科学国家实验室 BNLMS）李玉良团队在《化学通讯》（Chemical Communications, 2010, 46, 3256–3258, DOI: 10.1039/B922733D）发表「Architecture of graphdiyne nanoscale films」：以六炔基苯（hexaethynylbenzene）为单体，在铜箔表面通过交叉偶联（Glaser–Hay 型端炔偶联）反应，使铜箔同时充当反应基底与催化剂，制得面积约 3.61 cm² 的大面积连续石墨炔（graphdiyne, GDY）薄膜；器件电导率测量为 2.516×10⁻⁴ S·m⁻¹，表现出半导体性质。该论文被期刊选为 Showcase / Hot article。

结构上，石墨炔是由 sp² 苯环节点经 1,3-丁二炔（二炔）桥连共轭而成的二维平面全碳网络，与仅含 sp² 的石墨烯不同，它同时保留 sp 三键骨架与 sp² 共轭环，因而带有天然孔洞与理论上非零的直接带隙。密度泛函理论结合玻尔兹曼输运的早期预测给出约 0.46 eV 的直接带隙，并预期室温面内电子迁移率可达 10⁴–10⁵ cm²·V⁻¹·s⁻¹ 量级。该方向**迄今尚未获得诺贝尔化学奖**。

## 生产工艺（化学合成路线）

- **单体与底物**：六炔基苯（一分子苯环上六个位点均带端炔基）作为前驱体；铜箔既是生长基底也是 Glaser–Hay 偶联的铜催化剂来源。
- **成膜反应**：在有机碱助催化剂与含铜氛围下，相邻分子的端炔发生氧化偶联生成丁二炔（–C≡C–C≡C–）桥，逐步在铜箔二维方向交联成连续网络，铜箔可经刻蚀去除。
- **工艺难点**：单晶/高有序度、缺陷密度与大面积均匀性的可控仍是核心瓶颈；后续发展出改性 Glaser–Hay、界面生长、粉末液相聚合、衬底转移等路线。
- **可验证指标**：电导率（2010 年薄膜 2.516×10⁻⁴ S·m⁻¹ 量级）、FT-IR/拉曼二炔特征峰、XRD/SAED 层状有序、AFM 厚度与形貌。

## 应用场景

- **储能**：作为锂离子/钠离子电池负极（N、P、As 掺杂石墨炔被报道具有优异储锂性能），以及锂金属负极骨架与界面。
- **催化与光催化**：作为无金属电子传输层或助催化剂增强 TiO₂ 等半导体的光催化活性，也用于电催化（析氢、CO₂ 还原等）的碳基载体。
- **半导体与光电器件**：理论带隙与高迁移率使其被视为潜在的二维半导体、透明导电与柔性电子材料。
- **分离与吸附**：天然纳米孔结构用于分子筛分与气体吸附。

## 待解命题

本课题为材料化学类议题，其核心开放命题可表述为：

> 能否发展出可放大、高结晶度、缺陷可控的石墨炔（及其 sp/sp² 碳同素异形体）化学合成路线，并在可重复实验中稳定达到理论预测的带隙、迁移率与宏观导电性，从而将「首个化学合成的非天然全碳二维材料」从实验室薄膜推进到可器件化、可量产的材料体系？

该命题属于合成化学与材料表征交叉，本仓库不提供证明，仅以 `Topic.lean` 中的占位 `sorry` 标记为开放目标。

## 预期贡献

- 梳理石墨炔 2010 年首次化学合成（Li G., Li Y. 等）的单体—偶联—成膜路线与结构特征。
- 记录其理论电子结构（约 0.46 eV 直接带隙、高迁移率预测）与储能、催化、半导体等应用方向的证据口径。
- 厘清石墨炔（全碳 sp/sp² 网络）与石墨烯（sp²）、富勒烯/碳纳米管、以及 MOF/COF 有机—金属/共价框架材料之间的概念边界。

## 局限与风险

- 2010 年薄膜为多晶、低有序度样品，实测电导率与理论迁移率差距大；单晶生长、大面积高质量制备仍未通用化。
- 理论带隙/迁移率随样品、测量方法与模型差异较大，文献数值分散，不宜当作确定材料参数引用。
- 多数应用（储能、催化、光电）处于实验室演示阶段，缺乏成熟量产与行业验证。
- 该方向是否会被提名或获得诺贝尔化学奖无法核实（提名保密），本仓库不作任何获奖预测；其国际大奖背书（引文桂冠/突破奖等）目前有限。
- 本仓库为开放命题 stub，云端无 Lean 工具链与 Mathlib，`candidateStatement` 为占位，不构成形式化定理。

## 关键资料 References

1. Li G., Li Y., Liu H., Guo Y., Li Y., Zhu D., "Architecture of graphdiyne nanoscale films", Chemical Communications 46, 3256–3258 (2010), DOI: 10.1039/B922733D（RSC 论文页，含作者机构与摘要）：https://pubs.rsc.org/en/Content/ArticleLanding/2010/CC/B922733D
2. 中国科学院化学研究所《化学所成功合成新的碳同素异形体——石墨炔》（六炔基苯铜片偶联、3.61 cm² 薄膜、半导体性质与应用前景）：http://www.iccas.ac.cn/news/kyjz/202307/t20230726_6835130.html
3. "Excellent Anode Performance of N-, P-, and As-Doped Graphdiynes for Lithium-Ion Batteries", ACS Omega（含 0.46 eV 带隙与 10⁵ 量级迁移率的理论回顾）：https://pubs.acs.org/doi/full/10.1021/acsomega.3c04605
4. Graphdiyne: synthesis, properties, and applications（综述，结构、带隙与应用）：http://jinzhanggroup.pku.edu.cn/publications/254.pdf
5. 2026 年诺贝尔化学奖官方公布（Kagan / Soai，不对称合成非线性效应与自催化，避让参照）：https://www.nobelprize.org/prizes/chemistry/2026/press-release/

## 仓库结构

```
.
├── README.md        # 中文摘要（本文件）
├── README.en.md     # 与中文逐条对齐的英文摘要
├── Topic.lean       # Lean 4 开放命题 stub（sorry 为未完成证明的开放目标）
├── lakefile.toml    # Lake 配置，lean_lib 名 NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md     # 0.1.0 初始条目（中英双语）
```

## 许可 / License

本仓库以 Apache-2.0 许可发布；内容为公开资料整理，不代表相关机构立场。
