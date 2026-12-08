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

左侧通用视觉提取模块继承自LLaVA的架构。模型的创新来自中间QAVA的模块（借鉴了Q-Former），根据当前的前侧任务，从原始视觉特征中提取出更有针对性的信息，然后采用已有的 Vicuna v1.5 作为语言骨干，通过训练把这些模块连接起来。

``` QAVA的输入
query_output = self.get_model().misinformation_projector.bert(
    text_Qformer.input_ids,  #问题文字tokenizer的编号
    attention_mask=Qformer_atts,
    query_embeds=query_tokens, #可学习向量提取任务相关的视觉信息
    encoder_hidden_states=image_features_layernorm,  #Vision Encoder 的输入，归一化后送入QAVA的图像特征向量
    encoder_attention_mask=image_atts,
    return_dict=True,
)
```

三个输入分别来自Vision Encoder的图像特征，可训练参数（学习如何提取任务相关信息），任务问题编码（告诉模型需要检测什么）。
            ![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(13%2C%2013%2C%2013\)%22%20viewBox%3D%220%200%20340%20300%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%225%22%20y%3D%225%22%20width%3D%22155%22%20height%3D%2245%22%20rx%3D%225%22%20fill%3D%22%235287cf%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%235287cf%22%2F%3E%3Ctext%20x%3D%2282.5%22%20y%3D%2222%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ELearnable%20Tokens%3C%2Ftext%3E%3Crect%20x%3D%2230%22%20y%3D%2229%22%20width%3D%2216%22%20height%3D%2213%22%20fill%3D%22%235287cf%22%20fill-opacity%3D%22.4%22%20stroke%3D%22%235287cf%22%2F%3E%3Crect%20x%3D%2252%22%20y%3D%2229%22%20width%3D%2216%22%20height%3D%2213%22%20fill%3D%22%235287cf%22%20fill-opacity%3D%22.4%22%20stroke%3D%22%235287cf%22%2F%3E%3Crect%20x%3D%2274%22%20y%3D%2229%22%20width%3D%2216%22%20height%3D%2213%22%20fill%3D%22%235287cf%22%20fill-opacity%3D%22.4%22%20stroke%3D%22%235287cf%22%2F%3E%3Crect%20x%3D%2296%22%20y%3D%2229%22%20width%3D%2216%22%20height%3D%2213%22%20fill%3D%22%235287cf%22%20fill-opacity%3D%22.4%22%20stroke%3D%22%235287cf%22%2F%3E%3Crect%20x%3D%22118%22%20y%3D%2229%22%20width%3D%2216%22%20height%3D%2213%22%20fill%3D%22%235287cf%22%20fill-opacity%3D%22.4%22%20stroke%3D%22%235287cf%22%2F%3E%3Crect%20x%3D%22180%22%20y%3D%225%22%20width%3D%22155%22%20height%3D%2245%22%20rx%3D%225%22%20fill%3D%22%23629b59%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%23629b59%22%2F%3E%3Ctext%20x%3D%22257.5%22%20y%3D%2222%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EQuestion%20Tokens%3C%2Ftext%3E%3Crect%20x%3D%22218%22%20y%3D%2229%22%20width%3D%2216%22%20height%3D%2213%22%20fill%3D%22%23629b59%22%20fill-opacity%3D%22.4%22%20stroke%3D%22%23629b59%22%2F%3E%3Crect%20x%3D%22240%22%20y%3D%2229%22%20width%3D%2216%22%20height%3D%2213%22%20fill%3D%22%23629b59%22%20fill-opacity%3D%22.4%22%20stroke%3D%22%23629b59%22%2F%3E%3Crect%20x%3D%22262%22%20y%3D%2229%22%20width%3D%2216%22%20height%3D%2213%22%20fill%3D%22%23629b59%22%20fill-opacity%3D%22.4%22%20stroke%3D%22%23629b59%22%2F%3E%3Crect%20x%3D%22284%22%20y%3D%2229%22%20width%3D%2216%22%20height%3D%2213%22%20fill%3D%22%23629b59%22%20fill-opacity%3D%22.4%22%20stroke%3D%22%23629b59%22%2F%3E%3Cpath%20d%3D%22M82%2050%20V62%20H200%20V80%20M258%2050%20V62%20H200%22%20fill%3D%22none%22%20stroke%3D%22%23888%22%2F%3E%3Crect%20x%3D%22112%22%20y%3D%2280%22%20width%3D%22176%22%20height%3D%2238%22%20rx%3D%225%22%20fill%3D%22%23d97706%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%23d97706%22%2F%3E%3Ctext%20x%3D%22200%22%20y%3D%2296%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ESelf-Attention%3C%2Ftext%3E%3Ctext%20x%3D%22200%22%20y%3D%22110%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%E7%90%86%E8%A7%A3%E4%BB%BB%E5%8A%A1%E9%97%AE%E9%A2%98%3C%2Ftext%3E%3Cpath%20d%3D%22M200%20118%20V140%22%20stroke%3D%22currentColor%22%2F%3E%3Crect%20x%3D%22112%22%20y%3D%22140%22%20width%3D%22176%22%20height%3D%2240%22%20rx%3D%225%22%20fill%3D%22%23d97706%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%23d97706%22%2F%3E%3Ctext%20x%3D%22200%22%20y%3D%22155%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ECross-Attention%3C%2Ftext%3E%3Ctext%20x%3D%22200%22%20y%3D%22170%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%E6%8F%90%E5%8F%96%E7%9B%B8%E5%85%B3%E8%A7%86%E8%A7%89%E7%89%B9%E5%BE%81%3C%2Ftext%3E%3Crect%20x%3D%222%22%20y%3D%22140%22%20width%3D%2292%22%20height%3D%2240%22%20rx%3D%225%22%20fill%3D%22%235287cf%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%235287cf%22%2F%3E%3Ctext%20x%3D%2248%22%20y%3D%22155%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EImage%20Features%3C%2Ftext%3E%3Ctext%20x%3D%2248%22%20y%3D%22170%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EK%20%2F%20V%3C%2Ftext%3E%3Cpath%20d%3D%22M94%20160%20H112%20l-5%20-4%20m5%204%20l-5%204%22%20stroke%3D%22%235287cf%22%20fill%3D%22none%22%2F%3E%3Ctext%20x%3D%22210%22%20y%3D%22132%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%3EQ%3C%2Ftext%3E%3Cpath%20d%3D%22M200%20180%20V195%22%20stroke%3D%22currentColor%22%2F%3E%3Crect%20x%3D%22112%22%20y%3D%22195%22%20width%3D%22176%22%20height%3D%2236%22%20rx%3D%225%22%20fill%3D%22%23d97706%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%23d97706%22%2F%3E%3Ctext%20x%3D%22200%22%20y%3D%22217%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EFeed%20Forward%3C%2Ftext%3E%3Cpath%20d%3D%22M298%20231%20H310%20V80%20H298%22%20stroke%3D%22%23888%22%20fill%3D%22none%22%20stroke-dasharray%3D%224%203%22%2F%3E%3Ctext%20x%3D%22326%22%20y%3D%22158%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%C3%97N%3C%2Ftext%3E%3Cpath%20d%3D%22M200%20231%20V252%20l-4%20-4%20m4%204%20l4%20-4%22%20stroke%3D%22currentColor%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2280%22%20y%3D%22253%22%20width%3D%22240%22%20height%3D%2240%22%20rx%3D%225%22%20fill%3D%22%235287cf%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%235287cf%22%2F%3E%3Ctext%20x%3D%22200%22%20y%3D%22270%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ETask-Oriented%20Visual%20Tokens%3C%2Ftext%3E%3Ctext%20x%3D%22200%22%20y%3D%22284%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%E4%BB%BB%E5%8A%A1%E5%AF%BC%E5%90%91%E7%9A%84%E8%A7%86%E8%A7%89%E7%89%B9%E5%BE%81%3C%2Ftext%3E%3C%2Fsvg%3E)

这里视觉模块采取了双分支的策略，通用信息保留图像整体的视觉特征，然后任务相关信息被另一条分支针对性增强与检测问题相关的视觉特征（QAVA）。

图中右侧代表文本编码，告诉LLM应该完成什么具体的推理任务，告诉QAVA模块应该重点提取哪些视觉信息。
![[Pasted image 20261207220957.png]]

![[Pasted image 20261207221023.png|627]]

| 指标        | 结果     | 论文结果   |
| --------- | ------ | ------ |
| Acc       | 87.2%  | 87.3%  |
| Macro- F1 | 85.37% | 85.42% |
