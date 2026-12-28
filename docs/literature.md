<!-- markdownlint-disable MD024 -->
# Prompt Engineering 方法文献综述

这八篇论文讨论了提示中哪些部分可以改变，以及怎样判断改变是否有效。
前四篇讨论文字指令、模型程序和人类反馈，第五至七篇比较候选提示和范例，最后一篇讨论视觉定位中的连续提示。
各篇使用的任务、模型和指标不同，文中的结果只在相应实验范围内成立。

## EvoPrompt [1]

### 核心思路

把一组自然语言指令视为种群。语言模型改写和组合候选指令，任务得分决定哪些候选会保留到下一轮。

### 输入/输出

- **输入**包括初始指令、目标任务和评估样例。
- **输出**是搜索中在评估样例上得分最高的候选指令。

### 优缺点

- **优点**是可以在无法访问模型内部梯度时自动改写指令。
- **局限**是多轮生成和评估消耗模型调用次数，结果也受初始候选影响。

## TextGrad [2]

### 核心思路

语言模型用自然语言描述输出的问题，再沿计算图把反馈传回需要修改的文本。
“梯度”指对上游变量的文字建议，建议的质量取决于评价者。

### 输入/输出

- **输入**包括可修改的文本、生成过程和评价目标。
- **输出**包括对各个变量的反馈和按反馈修订的文本。

### 优缺点

- **优点**是同一套反馈机制可以用于多个相互依赖的文本步骤。
- **局限**是反馈可能不一致，多次修订也不保证结果更好。

## DSPy [3]

### 核心思路

开发者声明每一步需要的输入和输出，再用程序组合各个模块。编译器根据训练样例和任务指标为模块选择示例等参数。

### 输入/输出

- **输入**包括程序、训练样例和目标指标。
- **输出**是编译后的模型调用程序。

### 优缺点

- **优点**是模块可复用，程序结构和具体示例可以分别维护。
- **局限**是编译需要评估预算，指标选择会影响编译结果。

## APOHF (Prompt Optimization with Human Feedback) [4]

### 核心思路

让用户比较两条提示产生的答案，用成对偏好指导后续候选的选择。

### 输入/输出

- **输入**包括成对的提示、对应的答案和用户的偏好选择。
- **输出**是根据已有反馈选出的提示。

### 优缺点

- **优点**是用户只需表达偏好，无需为每个答案打分。
- **局限**是收集人工反馈需要时间，不同评审者的标准也可能冲突。

## HbBoPs (Hyperband-based Bayesian Optimization for Black-box Prompt Selection) [5]

### 核心思路

用指令和范例的表示估计候选提示的表现，再由 Hyperband 分配不同规模的评估预算。

### 输入/输出

- **输入**包括候选提示、评估数据和可用预算。
- **输出**是给定预算内从集合中选出的提示。

### 优缺点

- **优点**是先用较少样例初筛候选，再把更多评估预算分给有希望的候选。
- **局限**是可选范围取决于候选集合，早期的小样本评分也可能失准。

## IO vs EO (Instruction Optimization vs Exemplar Optimization) [6]

### 核心思路

Wan 等人比较了指令优化（IO）、范例优化（EO）以及二者结合时的表现，考察各部分对结果的贡献。

### 输入/输出

- **输入**包括任务、候选指令与输入输出范例。
- **输出**包括各组提示在不同任务上的表现及对照分析。

### 关键发现

- 在部分任务上，简单的范例优化就能超过更复杂的指令优化。
- 在论文报告的实验中，合适的组合可以超过单独优化的结果。

### 优缺点

- **优点**是区分了指令与范例各自的作用，便于理解结果差异。
- **局限**是结论取决于实验选用的模型、任务和比较方法，不能直接推断所有场景的最佳组合。

## EASE (Efficient ordering-aware automated SElection of exemplars) [7]

### 核心思路

用预训练语言模型表示排好顺序的范例集合，再用神经老虎机算法同时考虑范例的选择和排列。

### 输入/输出

- **输入**包括待选范例和用于评估的任务样例。
- **输出**是一组可供同一任务的不同查询复用的有序范例。

### 优缺点

- **优点**是考虑了顺序影响，推理时无需为每个查询重新检索范例。
- **局限**是可用范例受候选池限制，任务级选择也可能遗漏特定查询所需的信息。

## Diff-Prompt [8]

### 核心思路

给定一张图和“左边戴帽子的人”这样的描述，模型要找出文字指向的目标。
作者用目标掩码监督扩散模型生成连续提示向量，使视觉语言模型能利用更细的空间信息。

### 输入/输出

- **输入**包括图像和指代表达，训练时另有目标掩码提供监督。
- **输出**是供多模态模型使用的提示向量。下游任务用这些向量定位图中目标。

### 优缺点

- **优点**是提示能携带目标的位置与形状信息。论文表 1 报告，在 RefCOCO 验证集上，
  首个候选正确定位目标的比例（R@1）从基线 GLIP-T (A) 的 31.82% 提升到 37.94%。
- **局限**是多步去噪增加推理开销，论文实现的生成器还受 224 × 224 输入分辨率限制，见附录 H。
  这些实验只支持关于视觉定位的结论，无法据此判断自然语言指令的质量。

## 参考文献

[1] Guo Q. et al. [EvoPrompt: Connecting LLMs with Evolutionary Algorithms Yields Powerful Prompt Optimizers](https://arxiv.org/abs/2309.08532). ICLR 2024.

[2] Yuksekgonul M. et al. [TextGrad: Automatic “Differentiation” via Text](https://arxiv.org/abs/2406.07496). 2024 年预印本，期刊版题为 [Optimizing generative AI by backpropagating language model feedback](https://doi.org/10.1038/s41586-025-08661-4)，Nature，2025.

[3] Khattab O. et al. [DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines](https://arxiv.org/abs/2310.03714). ICLR 2024.

[4] Lin X. et al. [Prompt Optimization with Human Feedback](https://arxiv.org/abs/2405.17346). 2024.

[5] Schneider L. et al. [Hyperband-based Bayesian Optimization for Black-box Prompt Selection](https://arxiv.org/abs/2412.07820). ICML 2025.

[6] Wan X. et al. [Teach Better or Show Smarter? On Instructions and Exemplars in Automatic Prompt Optimization](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6b031defd145b02bed031093d8797bb3-Abstract-Conference.html). NeurIPS 37, 2024, 58174–58244.

[7] Wu Z. et al. [Prompt Optimization with EASE? Efficient Ordering-aware Automated Selection of Exemplars](https://proceedings.neurips.cc/paper_files/paper/2024/file/dd8e7dae18cecd7c9137840161e1bf62-Paper-Conference.pdf). NeurIPS 37, 2024, 122706–122740.

[8] Yan W. et al. [Diff-Prompt: Diffusion-Driven Prompt Generator with Mask Supervision](https://arxiv.org/abs/2504.21423). ICLR 2025. [OpenReview](https://openreview.net/forum?id=LfghnrSJNg).
