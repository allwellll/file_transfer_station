{
  "meta": {
    "title": "同一份权重，两套概率：大模型 RL 里的“训推不一致”为什么这么难搞？",
    "source_article": "https://normaluhr.github.io/zh/p/trainer-generator-consistency/",
    "target_duration_sec": 450,
    "resolution": "1920x1080",
    "fps": 60,
    "style": "dark_geek_vector_animation",
    "tts_speed_chars_per_min": 240,
    "color_palette": {
      "background": "#0F172A",
      "trainer": "#38BDF8",
      "generator_prefill": "#34D399",
      "generator_decode": "#F59E0B",
      "alert_clipping_error": "#F43F5E",
      "neutral_text": "#E2E8F0",
      "neutral_panel": "#334155"
    }
  },
  "scenes": [
    {
      "scene_id": "S01",
      "title": "开篇悬念——还没起跑，梯度先被“罚下场”",
      "start_time": "00:00",
      "end_time": "00:50",
      "duration_sec": 50,
      "narration": "在大模型强化学习，比如 PPO 或者 GRPO 里，我们都有一个非常符合直觉的预期：推理引擎刚采完一批回答，训练引擎还没开始更新权重，两边加载的是完全同一份参数，那它们算出来的 token 概率应该一模一样，importance ratio 严格等于 1。但现实很骨感。哪怕权重一字不差，训练端和推理端算出来的 log-prob 也经常对不上。后果有多严重？假设你的 PPO 截断阈值 epsilon 是 0.2，只要两端对数概率差了 0.25，ratio 就会飙到 1.284，直接冲出 1.2 的红线。还没开始第一次参数更新，这个好不容易采出来的正样本，梯度就已经被 clip 成了零。甚至就算没越界，它也会提前吃掉你本就不宽裕的更新空间。这就是大模型 RL 里最让人头疼的幽灵——训推不一致。今天我们就把这只幽灵拆开看看，它到底为什么这么难搞？",
      "latex_formulas": [
        "\\rho_t = \\log \\pi_\\theta - \\log \\pi_{\\text{generator}}",
        "r_t = e^{\\rho_t}",
        "\\epsilon = 0.2, \\quad \\rho_t = 0.25 \\implies r_t \\approx 1.284 > 1.2"
      ],
      "shots": [
        {
          "shot_id": "S01-01",
          "time_range": "00:00-00:15",
          "visual_components": ["WeightsCube", "TrainerModule", "GeneratorModule", "DataFlowLines"],
          "animation_directives": "中央发光立方体标注'同一份权重 Weights v1'，左右分叉连线分别接入蓝色 Trainer 与橙色 Generator。",
          "on_screen_text": ["Weights v1", "Trainer", "Generator"]
        },
        {
          "shot_id": "S01-02",
          "time_range": "00:15-00:30",
          "visual_components": ["NumberLineAxis", "SafeZoneHighlight", "GaugePointer"],
          "animation_directives": "展开横向数轴，中间绿色高亮区间 [0.8, 1.2]，指针稳停在 1.0。",
          "on_screen_text": ["PPO 安全区 [0.8, 1.2]", "理论值 r_t = 1.0"]
        },
        {
          "shot_id": "S01-03",
          "time_range": "00:30-00:42",
          "visual_components": ["GaugePointer", "AlertLight", "ScissorsIcon", "GradientBar"],
          "animation_directives": "橙色指针剧烈右跳冲出 1.2 红线停在 1.284；红灯闪烁，剪刀剪断梯度条归零。",
          "on_screen_text": ["r_t = 1.284 > 1.2", "grad = 0 (Clipped)"]
        },
        {
          "shot_id": "S01-04",
          "time_range": "00:42-00:50",
          "visual_components": ["TitleCard"],
          "animation_directives": "镜头拉远，主标题渐显。",
          "on_screen_text": ["训推不一致（Trainer-Generator Mismatch）", "为什么对齐它这么难？"]
        }
      ]
    },
    {
      "scene_id": "S02",
      "title": "第一重陷阱——“掩耳盗铃”的重算指标",
      "start_time": "00:50",
      "end_time": "01:35",
      "duration_sec": 45,
      "narration": "很多人第一反应是：我把训练端更新前自己重算的 old_log_prob 当分母不就行了吗？你看，监控里的起始 ratio 瞬间变成了完美的 1！别高兴太早，这其实是在掩耳盗铃。我们可以把真实的 ratio 拆成两项的乘积：第一项是训练端自己跟自己比，衡量参数更新的幅度；第二项是同一份权重下，训练端和推理端的引擎差异。举个例子：推理端生成某个词时概率是 0.20，训练端没更新前重算却是 0.22，起点就已经偏了 10%。等你更新一步涨到 0.231，只看第一项你会以为只变了 5%，但相对于真正把数据采出来的推理分布，总偏移已经高达 15.5%。重算分母只是把问题从监控面板里藏起来了，数据依然是推理引擎采出来的，分布偏差一分没少。",
      "latex_formulas": [
        "\\frac{\\pi_\\theta}{\\pi_{\\text{generator}}} = \\underbrace{\\frac{\\pi_\\theta}{\\pi_{\\text{old}}}}_{\\text{同一引擎：更新前后}} \\times \\underbrace{\\frac{\\pi_{\\text{old}}}{\\pi_{\\text{generator}}}}_{\\text{同一权重：两个引擎}}"
      ],
      "shots": [
        {
          "shot_id": "S02-01",
          "time_range": "00:50-01:08",
          "visual_components": ["TrainerModule", "DashedOldBox", "GreenStatusBadge"],
          "animation_directives": "Trainer 框内复制灰色虚线框 pi_old，弹出绿色卡片显示 Ratio = 1.00 一切正常。",
          "on_screen_text": ["Ratio = 1.00", "一切正常？"]
        },
        {
          "shot_id": "S02-02",
          "time_range": "01:08-01:22",
          "visual_components": ["FormulaSplitView", "ColorBrackets"],
          "animation_directives": "绿色卡片裂开，展开乘法拆分公式；左侧蓝色括号，右侧红橙色警告框。",
          "on_screen_text": ["同一引擎：更新前后", "同一权重：两个引擎"]
        },
        {
          "shot_id": "S02-03",
          "time_range": "01:22-01:35",
          "visual_components": ["ThreeBarChart", "MaskOverlay", "DashedDiffLine"],
          "animation_directives": "三根柱子依次升起：0.20(橙) -> 0.22(浅蓝, +10%) -> 0.231(深蓝, +5%)；遮罩先遮住橙柱只留 1.05，随后变半透明露出隐藏的 10% 起点偏差。",
          "on_screen_text": ["Generator: 0.20", "Trainer(old): 0.22 (×1.1)", "Trainer(new): 0.231 (×1.05)", "真实总 Ratio = 1.155"]
        }
      ]
    },
    {
      "scene_id": "S03",
      "title": "底层算子之难——浮点数没有结合律，Batch 改变命运",
      "start_time": "01:35",
      "end_time": "02:35",
      "duration_sec": 60,
      "narration": "那好，既然权重一模一样，为什么两边算出来的数会不一样？因为数学公式里的模型，和显卡里跑出来的程序，根本是两回事。第一个拦路虎，藏在最底层的浮点数里。在 FP32 精度下，加法不满足结合律。看这组数：10 的 8 次方加上负 10 的 8 次方再加 1，结果是 1；但如果先算负 10 的 8 次方加 1，因为量级差太大，这个 1 会直接被精度吃掉，最后算出来竟然是 0。放到 GPU 上，矩阵乘法要做海量累加。Batch 大的时候，行与行之间并行度就够了；Batch 小的时候，kernel 为了压榨算力，会把求和维度切开并行算。结果就是，只要跟你拼车进同一个 Batch 的请求变了，你的加法顺序就变了，输出 logits 也就变了。哪怕锁死随机种子都没用，因为差异在采样之前就已经诞生了。更麻烦的是算子融合。就算你把两端都设成 BF16，一条路径算完一步就舍入存回显存，另一条融合路径在寄存器里留着高精度中间值，最后才舍入。起点和终点都是 BF16，中间却悄悄走岔了路。",
      "latex_formulas": [
        "(10^8 + (-10^8)) + 1 = 1 \\quad \\text{vs} \\quad 10^8 + ((-10^8) + 1) = 0",
        "R(g(R(f(x)))) \\neq R(g(f(x)))"
      ],
      "shots": [
        {
          "shot_id": "S03-01",
          "time_range": "01:35-01:55",
          "visual_components": ["FloatCollisionSplitView"],
          "animation_directives": "上行：10^8 与 -10^8 湮灭成 0，接住 +1 输出 1。下行：-10^8 与 +1 碰撞，+1 碎裂消失(FP32精度吞没)，再与 10^8 碰撞输出 0。",
          "on_screen_text": ["FP32 浮点加法不满足结合律", "精度吞没"]
        },
        {
          "shot_id": "S03-02",
          "time_range": "01:55-02:15",
          "visual_components": ["MatMulGridCompare"],
          "animation_directives": "左：Batch=1 瘦长条，求和维度切 4 段并行归约。右：Batch=64 大矩阵，每行顺序累加。",
          "on_screen_text": ["Batch = 1 (切分求和维度)", "Batch = 64 (按行并行)", "换个 Batch，加法顺序就变了"]
        },
        {
          "shot_id": "S03-03",
          "time_range": "02:15-02:35",
          "visual_components": ["PipelineCompare", "RoundingFunnel"],
          "animation_directives": "两条 BF16 流水线：上方 f 和 g 之间有红色截断漏斗 R；下方融合胶囊只在末尾过一次漏斗 R。",
          "on_screen_text": ["最终 dtype 相同 ≠ 中间计算相同"]
        }
      ]
    },
    {
      "scene_id": "S04",
      "title": "架构放大器——Prefill vs Decode 与 MoE 的“蝴蝶效应”",
      "start_time": "02:35",
      "end_time": "03:40",
      "duration_sec": 65,
      "is_hero_scene": true,
      "narration": "你以为只有训练和推理两端会打架？不，哪怕在推理引擎自己家里，Prefill 和 Decode 也在打架。Prefill 是一次性吃掉整段 prompt，Decode 是一个词一个词往外蹦，还得反复读取以前存下的 KV Cache。为了追求极致吞吐，引擎往往会给它们派不同的 kernel，甚至改变数学计算顺序。比如 DeepSeek 的 MLA 注意力，数学上把投影矩阵 W 合并到 Key 还是合并到 Query 完全等价，但落到显卡里，乘加顺序和舍入点全变了。你可能会想：这点微小的浮点误差，翻得起多大浪？在稠密模型里或许还能忍，但一碰到 MoE 混合专家模型，它就是一场蝴蝶效应。看这个极简的 Top-1 路由例子：两个专家输出分别是 +1 和 -1。Prefill 算出来的路由打分是 1.0001 比 1.0000，选了专家 A，最终这个词的概率是 73%。而 Decode 仅仅因为 0.0002 的浮点偏差，打分变成了 0.9999 比 1.0000，一脚踩空切到了专家 B，同一个词的概率瞬间暴跌到 27%！0.0002 的误差，经过离散路由的开关，硬生生放大成了 log-prob 整整 1.0 的天堑。",
      "latex_formulas": [
        "\\mathbf{q}^\\top(W\\mathbf{c}) = (W^\\top\\mathbf{q})^\\top\\mathbf{c}"
      ],
      "shots": [
        {
          "shot_id": "S04-01",
          "time_range": "02:35-02:58",
          "visual_components": ["GeneratorInternalSplit", "MLAMorphFormula"],
          "animation_directives": "Generator 拆分为绿色 Prefill 与橙色 Decode(带 KV Cache)；上方 MLA 公式括号从右侧滑向左侧。",
          "on_screen_text": ["Prefill (整段吞吐)", "Decode (逐词 + KV Cache)", "实数等价，浮点不等价"]
        },
        {
          "shot_id": "S04-02",
          "time_range": "02:58-03:25",
          "visual_components": ["MoERouterScale", "ExpertNodes", "ProbabilityCliffBar"],
          "animation_directives": "极微天平左侧 1.0001、右侧 1.0000，微倾左侧，电流接通 Expert A (+1)，右侧概率柱飙升至 73.11%。",
          "on_screen_text": ["Prefill: [1.0001, 1.0000]", "Expert A (+1)", "概率: 73.11%"]
        },
        {
          "shot_id": "S04-03",
          "time_range": "03:25-03:40",
          "visual_components": ["MoERouterScale", "ShockwaveAlert", "ProbabilityCliffBar"],
          "animation_directives": "微风吹过，左侧降 0.0002 变为 0.9999；天平瞬间翻转，电流咔哒切向 Expert B (-1)，概率柱断崖暴跌至 26.89%，弹出红色冲击波。",
          "on_screen_text": ["Decode: [0.9999, 1.0000]", "Expert B (-1)", "概率: 26.89%", "0.0002 微扰 → 1.0 对数概率鸿沟"]
        }
      ]
    },
    {
      "scene_id": "S05",
      "title": "系统级隐形杀手——异步调度与“吃掉前缀”的鬼影",
      "start_time": "03:40",
      "end_time": "04:30",
      "duration_sec": 50,
      "is_hero_scene": true,
      "narration": "如果说数值误差还算“物理规律”，那更防不胜防的，是系统状态直接把两端的前缀搞错位了。在高并发的推理引擎里，当 KV Cache 显存紧张，调度器会把写到一半的请求先暂停踢出去，等有空位再恢复。为了不让 GPU 等 CPU，调度通常是异步的——也就是说，调度器决定暂停的那一刻，GPU 可能刚吐出一个新词 C，还飞在回传的路上。噩梦就在恢复时发生了：如果恢复消息里，把包含 C 的计数“3”，配上了还没收到 C 的列表 [P1, P2, P3, A, B]。Worker 一看，要恢复末尾 3 个输出，咔嚓一刀切下来——拿到的竟然是 [P3, A, B]！Prompt 里的最后一个词 P3 被误当成了模型自己写的输出。最可怕的是什么？P3 是个完全合法的词，程序不会报错，不会崩溃，引擎还会一本正经地接着往下写 D。等到训练端拿着正常记录去重算时，两边根本就在对两个不同的前文算概率，KL 曲线瞬间炸出一根参天尖刺。",
      "latex_formulas": [
        "\\log \\pi_\\theta(D \\mid x, A, B, C) \\quad \\text{vs} \\quad \\log \\pi_{\\text{generator}}(D \\mid x, A, B)"
      ],
      "shots": [
        {
          "shot_id": "S05-01",
          "time_range": "03:40-03:58",
          "visual_components": ["SchedulerQueue", "KVCacheMeter"],
          "animation_directives": "显存条变红报警，进行中的请求被标记 Preempt 踢出队列，随后 Resume 准备恢复。",
          "on_screen_text": ["KV Cache 紧张", "暂停 (Preempt) → 恢复 (Resume)"]
        },
        {
          "shot_id": "S05-02",
          "time_range": "03:58-04:18",
          "visual_components": ["AsyncPipeCPUGPU", "TokenListArray", "InFlightToken"],
          "animation_directives": "CPU 列表显示 [P1, P2, P3, A, B]，Token C 悬在 GPU→CPU 管道半空；恢复消息发出：output_len = 3 + 未含 C 的列表。",
          "on_screen_text": ["已报告列表: [P1, P2, P3, A, B]", "在途 Token: C (未到达)", "恢复计数: 3"]
        },
        {
          "shot_id": "S05-03",
          "time_range": "04:18-04:30",
          "visual_components": ["ArraySliceHighlight", "GreenFakeOKBadge"],
          "animation_directives": "红色选框机械切下末尾 3 项 [P3, A, B]，P3 变红标为误当输出；模型继续生成 D，右上角亮起'无报错/全合法'状态灯。",
          "on_screen_text": ["末尾切片 [-3:] → [P3, A, B]", "无报错 · 词表全合法 · KL 尖刺爆发"]
        }
      ]
    },
    {
      "scene_id": "S06",
      "title": "两大监控与采样幻觉——“均值正常”与“日志全绿”",
      "start_time": "04:30",
      "end_time": "05:45",
      "duration_sec": 75,
      "narration": "看到这你可能觉得：那我盯紧监控面板，把平均 KL 和 log-prob 差压到 0，总行了吧？不好意思，这里还藏着两大幻觉。第一，平均数的魔术。假设一万个 token，A 组每个都偏了 0.2；B 组有 9999 个完美一致，但有 1 个彻底崩了，差值高达 -20，两端概率差了整整九个数量级。你去算它们的均方误差，好家伙，两组算出来一模一样，都是 0.04！B 组甚至连 99 分位数都是 0。只看平均值，足以把一颗定时炸弹藏得严严实实。第二，哪怕两端 log-prob 逐位相等，你的采样也可能是全错的。比如开了温度 T=2，模型实际是按变平缓后的分布采样的，但如果推理框架默认返回的是没除以温度的 raw_logprobs，那你跟训练端一比，差值是 0，可重要性采样的权重全算错了。在投机采样或 MTP 里更魔幻：假设目标模型给 A 和 B 的概率是 0.6 和 0.4，草稿模型开了 Top-1，每次 100% 只提议 A。如果验证代码算接受率时，不小心把分母填成了截断前的 0.6，而不是实际提议概率 1，那接受率就变成 0.6 除以 0.6 等于 100%，最终样本里永远只会出现 A，B 彻底灭绝。最绝的是，两端记录 A 的概率依然都是 log 0.6，日志差值严格等于 0！",
      "latex_formulas": [
        "\\text{mean}(\\rho^2) = 0.2^2 = \\frac{9999 \\times 0 + 20^2}{10000} = 0.04",
        "a(y) = \\min\\left(1, \\frac{\\pi_{\\text{verifier}}(y)}{\\pi_{\\text{draft}}(y)}\\right)"
      ],
      "shots": [
        {
          "shot_id": "S06-01",
          "time_range": "04:30-04:55",
          "visual_components": ["DualDistributionChart", "DashboardMeters"],
          "animation_directives": "左：10000 个 0.2 均匀小柱。右：9999 平地 + 1 根冲顶红柱(20)。底部两仪表盘同显 mean=0.04，右侧 P99=0.00。",
          "on_screen_text": ["mean(ρ²) = 0.04", "P99 = 0.00", "概率相差 9 个数量级"]
        },
        {
          "shot_id": "S06-02",
          "time_range": "04:55-05:15",
          "visual_components": ["TempKnob", "DistCurve", "SealedLogprobTag"],
          "animation_directives": "温度旋钮转至 T=2，采样分布柱状图变平，但 raw_logprobs 贴封条纹丝不动，差值显示绿色 0.000。",
          "on_screen_text": ["T = 2", "raw_logprobs 差值 = 0", "真实采样分布已变"]
        },
        {
          "shot_id": "S06-03",
          "time_range": "05:15-05:45",
          "visual_components": ["SpeculativeFlow", "DrafterBot", "VerifierGate"],
          "animation_directives": "Drafter 机器人 100% 只出 A；Verifier 接受率分母误填 0.6 约分得 100%，流水线全出 A；右上角闪绿字'log-prob 差异 = 0'。",
          "on_screen_text": ["错误接受率: 0.6 / 0.6 = 100%", "Token B 彻底灭绝", "日志差异 = 0"]
        }
      ]
    },
    {
      "scene_id": "S07",
      "title": "破局之道——“三明治拆解法”与零差异排查",
      "start_time": "05:45",
      "end_time": "06:50",
      "duration_sec": 65,
      "is_hero_scene": true,
      "narration": "原因这么多，坑埋得这么深，工程上到底该怎么系统性地抓虫？文章给出了一套非常漂亮的“手术刀”思路，核心就一招：把推理端的 Prefill 插到中间，做一次三明治拆解。当你抓到一条异常回答，别急着瞎改学习率，先保留它最原始的 Token IDs——千万别只存文本，因为不同 Token 序列可能拼出一样的字。然后固定这套序列，清空前缀缓存，让推理引擎用干净的 Prefill 重新给整段话打一遍分。瞬间，原本一团乱麻的总差值，就被拆成了清晰的两段：如果 Trainer 和 Prefill 对不上，说明问题在两套引擎的整段前向计算，去查权重转换、算子精度和并行配置；如果 Trainer 和 Prefill 一致，但和实际 Decode 差很远，说明锅全在推理引擎内部的增量计算、KV 缓存，或者刚才说的暂停恢复状态机上。而且要注意，这两段必须都对齐——哪怕你把前一段压到零，只要后一段还留着 0.3 的差值，ratio 照样是 1.35，还是会触发 clipping。在此基础上，建立一套“零差异”诊断配置，并且记住三条铁律：第一，监控别只存均值，必须同时记最大值、超阈值计数和异常样本的完整状态；第二，验收绝不能只测初始权重，必须让模型真更新一步权重、走完同步再重测——不然同步代码漏传了一组 MoE 专家，初始状态根本测不出来；第三，如果用了温度采样或投机采样，除了比对评分，还得在固定前缀上做抽样频率检验，并人为触发一次“拒绝”，检查被作废的候选缓存是不是真的清空回退干净了。",
      "latex_formulas": [
        "\\rho_t = (\\ell_t^{\\text{train}} - \\ell_t^{\\text{prefill}}) + (\\ell_t^{\\text{prefill}} - \\ell_t^{\\text{decode}})"
      ],
      "shots": [
        {
          "shot_id": "S07-01",
          "time_range": "05:45-06:10",
          "visual_components": ["SandwichSplitDiagram"],
          "animation_directives": "左蓝 Trainer、右橙 Decode 之间红线带问号；绿色 Prefill(干净缓存)从上方空降正中，将红线切为两段。",
          "on_screen_text": ["Trainer", "Generator Prefill (清空缓存重算)", "Actual Decode"]
        },
        {
          "shot_id": "S07-02",
          "time_range": "06:10-06:30",
          "visual_components": ["DiagnosticBranchTree"],
          "animation_directives": "左段亮红指向'跨引擎：权重/精度/并行'；右段亮红指向'同引擎：增量算子/KV缓存/恢复状态机'。",
          "on_screen_text": ["前半段异常 → 查跨引擎", "后半段异常 → 查推理内部"]
        },
        {
          "shot_id": "S07-03",
          "time_range": "06:30-06:50",
          "visual_components": ["ThreeIronRulesStamps"],
          "animation_directives": "依次盖下三个发光印章：保存原始 Token IDs、非零更新+权重同步、频率检验+主动注入故障。",
          "on_screen_text": ["铁律 1: 存原始 Token IDs & 极值", "铁律 2: 必测非零更新 + 权重同步", "铁律 3: 采样频率检验 + 故障注入"]
        }
      ]
    },
    {
      "scene_id": "S08",
      "title": "全局架构图与结语——分清“算法”与“系统”",
      "start_time": "06:50",
      "end_time": "07:30",
      "duration_sec": 40,
      "narration": "回到最开始的问题：训推不一致为什么这么难？因为它根本不是单一的某个 Bug，而是跨越了浮点硬件、融合算子、MoE 路由、异步调度器、KV 缓存管理，再到概率采样算法的全栈级难题。训练端内部、推理端内部、两端的交界处，甚至评分之外的采样分布，每一个环节都有自己的暗礁。在大模型 RL 的日常炼丹里，我们常常花大把时间调 KL 系数、换重要性采样变体，但如果不先把执行层面的账算清楚，你看到的每一次波动，都可能是系统伪影伪装成的算法现象。只有把系统执行的基线立稳了，我们讨论算法本身的效果，才算真正站在了坚实的地面上。如果觉得有收获，欢迎一键三连，我们下期见。",
      "latex_formulas": [],
      "shots": [
        {
          "shot_id": "S08-01",
          "time_range": "06:50-07:12",
          "visual_components": ["FullSystemMap"],
          "animation_directives": "展开系统全景地图，依次点亮四道防线：Trainer 内部、Generator 内部、跨引擎权重同步、实际采样分布校验。",
          "on_screen_text": ["Trainer 内部", "Generator 内部", "跨引擎与权重同步", "采样分布校验"]
        },
        {
          "shot_id": "S08-02",
          "time_range": "07:12-07:30",
          "visual_components": ["BalanceScale", "OutroCard"],
          "animation_directives": "全景图淡为暗纹，中央天平左侧'算法本身'、右侧'系统实现'恢复水平；浮现金句字幕与原文出处。",
          "on_screen_text": ["先对齐系统执行，再谈算法改进。", "参考文章：normaluhr.github.io"]
        }
      ]
    }
  ]
}