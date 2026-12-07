> [!note] Page [5590](zotero://open/library/items/VVUD5H8C?annotation=863JPT4M&page=5590)
>
> Model Input. [@yanTRUSTVLExplainableNews, {p. 5590}]

TRUST-VL 采取跨模态检索，具体来说使用三类证据：
- **直接证据（Direct Evidence）：** 使用文本 \(C_T\) 作为查询，通过图像检索器获取相关性最高的前 \(m\) 个图像证据，再通过图像到文本生成技术，将这些图像转换为文字描述（Caption）。
    
- **反向证据（Inverse Evidence）：** 同时，使用图像 \(C_I\) 作为查询，通过文本检索器获取相关性最高的前 \(n\) 个文本证据。
    
- **上下文证据（Context Evidence）：** 此外，TRUST-VL 还引入了上下文证据，例如维基百科文章或专家标注。这些证据由用户或者下游评测基准提供。

> [!note] Page [5589](zotero://open/library/items/VVUD5H8C?annotation=YMG5KLH2&page=5589)
>
> (1) Existing VLMs, pretrained on general vision-language tasks, often lack sensitivity to subtle visual artifacts and cross-modal semantic inconsistency; (2) annotation standards vary widely across existing datasets, complicating unified learning (Thorne et al., 2018; Suryavardan et al., 2023; Liu et al., 2024b; Luo et al., 2021a); and (3) most datasets lack explicit reasoning annotations, and provide only binary or categorical labels without detailing the intermediate reasoning steps behind the veracity judgment, thus limiting a model’s ability to generate interpretable and persuasive explanations for realworld fact-checking applications ( [@yanTRUSTVLExplainableNews, {p. 5589}]

现有的多模态信息监测领域面临的三个挑战：
1. 缺乏对细微失真的敏感性（细粒度）
2. 不同数据集的标准不统一（不同数据集具有不同的检测目标，标签体系，标注规则）--作者提出了自己的数据集，并根据这个数据集训练出模型权重。
3. 现有的数据集缺乏明确的推理标注（大多数数据集只提供了二分类或者多类别的标签，没有详细描述真实性判断的推理步骤）

> [!note] Page [5589](zotero://open/library/items/VVUD5H8C?annotation=IALGIRJI&page=5589)
>
> Related Work [@yanTRUSTVLExplainableNews, {p. 5589}]


 - **文本失真**　提取人物、时间和事件等可核查主张，对照上下文证据。讽刺、偏见和情绪可作为线索。

这种方法的局限性在于：即使文本描述完全正确，配上的图片也可能是错误的。因此，仅仅验证文本的真实性，并不能解决完整的多模态虚假信息检测问题。

- **视觉失真**　检查图像是否被后期篡改或由 AI 生成。人脸属性编辑可能保留人物身份与整体场景，需要关注嘴部、纹理、光照等细节。
    
- **跨模态失真**　检查图像是否属于配文所描述的事件。图 8 中人物和学校场景表面一致，反向检索却指向另一次学校访问，关键是核对照片对应的具体事件。
- ![[Pasted image 20261207202658.png]]

左侧通用视觉提取模块继承自LLaVA的架构。模型的创新来自中间QAVA的模块，根据当前的前侧任务，从原始视觉特征中提取出更有针对性的信息。