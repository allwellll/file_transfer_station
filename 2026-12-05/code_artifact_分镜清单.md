# 《同一份权重，两套概率》科普视频分镜清单

## 1. 全局视觉与色彩规范
*   **画布规格**：`1920x1080` / `60fps` / 深色极客矢量风（背景 `#0F172A`）
*   **色彩语义（全片统一）**：
    *   `#38BDF8`（科技蓝）：Trainer（训练端）
    *   `#34D399`（翡翠绿）：Generator Prefill（推理端整段重算）
    *   `#F59E0B`（琥珀橙）：Generator Decode（推理端实际生成）
    *   `#F43F5E`（珊瑚红）：Clipping 截断 / 误差 / 异常警告

---

## 2. 完整分镜表（共 8 幕 / 24 镜）

| 镜号 | 场景 | 时间段 | 画面组件（Manim/Remotion） | 核心动效描述 | 屏幕文字 / LaTeX 公式 | 对应口播要点 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **S01-01** | S01 开篇 | 00:00-00:15 | `WeightsCube`, `TrainerModule`, `GeneratorModule` | 发光权重立方体左右分叉，接入蓝(Trainer)与橙(Generator) | `Weights v1` / `Trainer` / `Generator` | PPO/GRPO 直觉预期：同权重 ratio 应为 1 |
| **S01-02** | S01 开篇 | 00:15-00:30 | `NumberLineAxis`, `SafeZoneHighlight` | 展开数轴，高亮 `[0.8, 1.2]` 安全区，指针稳停 `1.0` | $r_t = e^{\rho_t}$ / `理论值 1.0` | 现实中两端 log-prob 经常对不上 |
| **S01-03** | S01 开篇 | 00:30-00:42 | `GaugePointer`, `ScissorsIcon`, `GradientBar` | 指针冲出 `1.2` 停在 `1.284`，红灯闪烁，剪刀剪断梯度条 | $\rho_t=0.25 \implies r_t \approx 1.284$ / `grad = 0` | 没更新前正样本梯度已被 clip 归零 |
| **S01-04** | S01 开篇 | 00:42-00:50 | `TitleCard` | 镜头拉远，主标题渐显 | **训推不一致：为什么对齐它这么难？** | 提出核心问题，引入正片 |
| **S02-01** | S02 重算陷阱 | 00:50-01:08 | `TrainerModule`, `DashedOldBox`, `GreenStatusBadge` | Trainer 复制虚线框 $\pi_{\text{old}}$，弹出绿卡 `Ratio=1.00` | `Ratio = 1.00` / `一切正常？` | 工程常见操作：重算 old_log_prob 当分母 |
| **S02-02** | S02 重算陷阱 | 01:08-01:22 | `FormulaSplitView`, `ColorBrackets` | 绿卡裂开，展开乘法拆分公式，左右分别标蓝/红橙括号 | $\frac{\pi_\theta}{\pi_{\text{gen}}} = \frac{\pi_\theta}{\pi_{\text{old}}} \times \frac{\pi_{\text{old}}}{\pi_{\text{gen}}}$ | 拆成“更新前后”与“两套引擎差异” |
| **S02-03** | S02 重算陷阱 | 01:22-01:35 | `ThreeBarChart`, `MaskOverlay` | 三柱升起 `0.20→0.22→0.231`；遮罩隐藏橙柱后变半透明 | `×1.1` / `×1.05` / `总 Ratio = 1.155` | 只是藏起了起点 10% 偏差，分布偏差没少 |
| **S03-01** | S03 底层浮点 | 01:35-01:55 | `FloatCollisionSplitView` | 上行 `10^8` 与 `-10^8` 湮灭后 `+1=1`；下行 `+1` 被精度吞没得 `0` | $(10^8-10^8)+1=1$ vs $10^8+(-10^8+1)=0$ | FP32 加法不满足结合律 |
| **S03-02** | S03 底层浮点 | 01:55-02:15 | `MatMulGridCompare` | 左 `Batch=1` 切分求和维度；右 `Batch=64` 按行并行 | `换个 Batch，加法顺序就变了` | 拼车请求改变导致归约顺序与 logits 改变 |
| **S03-03** | S03 底层浮点 | 02:15-02:35 | `PipelineCompare`, `RoundingFunnel` | 上方两步间多一个红色舍入漏斗；下方融合算子末尾才舍入 | $R(g(R(f(x)))) \neq R(g(f(x)))$ | 最终 dtype 都是 BF16 不代表中间计算相同 |
| **S04-01** | S04 架构放大 | 02:35-02:58 | `GeneratorInternalSplit`, `MLAMorphFormula` | 推理端拆出绿 Prefill 与橙 Decode；MLA 公式括号左滑 | $\mathbf{q}^\top(W\mathbf{c}) = (W^\top\mathbf{q})^\top\mathbf{c}$ | 推理内部 Prefill 与 Decode 也在打架 |
| **S04-02** | S04 架构放大 ★ | 02:58-03:25 | `MoERouterScale`, `ExpertNodes`, `ProbabilityCliffBar` | 天平 `1.0001` vs `1.0000` 微倾左，接通 Expert A，概率飙至 73% | `Prefill → Expert A (+1) → 73.11%` | MoE 离散路由的蝴蝶效应（正常态） |
| **S04-03** | S04 架构放大 ★ | 03:25-03:40 | `MoERouterScale`, `ShockwaveAlert` | 微风降 `0.0002` 至 `0.9999`，天平翻转切 Expert B，概率暴跌至 27% | `0.0002 微扰 → 1.0 log-prob 鸿沟` | 0.0002 误差被开关放大成 1.0 鸿沟 |
| **S05-01** | S05 异步错位 | 03:40-03:58 | `SchedulerQueue`, `KVCacheMeter` | 显存条变红，请求被踢出(Preempt)再恢复(Resume) | `KV Cache 紧张 · 暂停与恢复` | 高并发下异步调度的暂停恢复机制 |
| **S05-02** | S05 异步错位 ★ | 03:58-04:18 | `AsyncPipeCPUGPU`, `TokenListArray`, `InFlightToken` | Token `C` 飞在管道半空，恢复消息混用 `计数=3` 与未含 `C` 的列表 | `[P1, P2, P3, A, B]` + `在途 C` + `len=3` | 恢复消息混用了两个时间点的进度 |
| **S05-03** | S05 异步错位 ★ | 04:18-04:30 | `ArraySliceHighlight`, `GreenFakeOKBadge` | 红框切下末尾 3 项 `[P3, A, B]`，继续写 `D`，亮起“无报错”绿灯 | `P3 被误当输出` / `无报错 · KL 尖刺` | 前缀错位但词表全合法，静默引爆 KL |
| **S06-01** | S06 监控幻觉 | 04:30-04:55 | `DualDistributionChart`, `DashboardMeters` | 10000 个 `0.2` 对比 1 个 `-20` 红巨柱，仪表盘同显 `0.04` | `mean(ρ²) = 0.04` / `P99 = 0.00` | 幻觉 1：平均值与 P99 会掩盖极端异常 |
| **S06-02** | S06 监控幻觉 | 04:55-05:15 | `TempKnob`, `DistCurve`, `SealedLogprobTag` | 旋钮转 `T=2`，分布变平但 `raw_logprobs` 贴封条不变 | `T=2` / `raw_logprobs 差=0` | 幻觉 2a：温度变换与 raw 返回模式错配 |
| **S06-03** | S06 监控幻觉 | 05:15-05:45 | `SpeculativeFlow`, `DrafterBot`, `VerifierGate` | Drafter 全出 A，分母误填 `0.6` 致 100% 接受，日志仍绿 | `0.6/0.6 = 100%` / `B 灭绝` / `日志差=0` | 幻觉 2b：投机采样接受率写错但评分全等 |
| **S07-01** | S07 破局之道 ★ | 05:45-06:10 | `SandwichSplitDiagram` | 绿色 Prefill(清缓存)空降 Trainer 与 Decode 正中，一刀切两段 | $\rho_t = (\ell^{\text{train}}-\ell^{\text{prefill}}) + (\ell^{\text{prefill}}-\ell^{\text{decode}})$ | 核心手术刀：Prefill 三明治拆解法 |
| **S07-02** | S07 破局之道 | 06:10-06:30 | `DiagnosticBranchTree` | 左段亮红查跨引擎；右段亮红查增量算子/缓存/状态机 | `前半段 → 跨引擎` / `后半段 → 推理内部` | 根据两段差值精准定位排查方向 |
| **S07-03** | S07 破局之道 | 06:30-06:50 | `ThreeIronRulesStamps` | 依次盖下三个发光印章 | `存 Token IDs` / `非零更新同步` / `频率+故障注入` | 工程落地的三条排查与验收铁律 |
| **S08-01** | S08 全景结语 | 06:50-07:12 | `FullSystemMap` | 全景架构图依次点亮四道防线形成闭环 | `Trainer内` / `Generator内` / `跨引擎` / `采样` | 训推不一致是全栈级难题，需分块设防 |
| **S08-02** | S08 全景结语 | 07:12-07:30 | `BalanceScale`, `OutroCard` | 天平左右“算法”与“系统”归于水平，金句与出处淡入 | **先对齐系统执行，再谈算法改进。** | 总结升华，引导三连 |

---

## 3. 重点高光镜头（Hero Shots ★）制作提示
1.  **S04-02 & S04-03（MoE 天平翻转）**：建议加入清脆的机械开关音效（Click/Snap）配合概率柱断崖下跌，强化“0.0002 → 1.0”的视觉反差。
2.  **S05-02 & S05-03（P3 误切）**：Token 块用不同底色区分 Prompt（冷灰）与 Output（琥珀橙），当 `P3` 被强行划入橙色区域时，给 `P3` 加上红色脉冲描边，一眼就能看懂错位原理。
3.  **S07-01（三明治拆解）**：绿色 Prefill 模块空降时配合“切片”动效，把原本纠缠的红线清晰断开，给观众带来“豁然开朗”的爽感。