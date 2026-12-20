**OMGUARD**，一个用于检测和缓解误导性信息遗漏的框架。核心是理解感知微调，对比基于新闻预览形成的理解与基于完整新闻上下文形成的理解，判断信息是否具有误导性，以及解释为什么具有误导性，并根据这个解释纠正原始内容。

> [!note] Page [6481](zotero://open/library/items/XMYVDZNB?annotation=BHULMR42&page=6481)
>
> the model performs  minimally invasive edits to the headline to reduce misleading interpretations relative to the full context. [@liWhatsLeftUnsaid, {p. 6481}]

# 2. 现有方法的不足
> [!note] Page [6480](zotero://open/library/items/XMYVDZNB?annotation=LYBSAUV4&page=6480)
>
> Many approaches emphasize fact verification and treat omission primarily as an auxiliary cue (Tang et al., 2025; Wang et al., 2025e). Other lines of work study creator intent (Wu et al., 2026; Wang et al., 2025d,c), framing strategies (Arora et al., 2025; Moernaut et al., 6480 2020; Lücking and Pfeiffer, 2012; Ali and Hassan, 2022), or clickbait engagement [@liWhatsLeftUnsaid, {p. 6480}]

没有充分研究信息遗漏导致读者对完整信息产生的错误理解，现有方法缺少消除新闻预览与误导性的机制。

构建了MM-MISLEADING 的多模态信息预览基准数据集。 通过认知模拟流程的构建，捕捉新闻预览与完整新闻的偏差，提供信息遗漏与误导性标签，支持判断的解释依据，高质量纠正内容。发现当前代表性大语言视觉模型（LVLMs）的缺陷：**这些模型往往无法有效比较新闻预览与完整新闻上下文，从而系统性地无法识别由信息遗漏引起的、构成误导性的细微理解偏差。**

