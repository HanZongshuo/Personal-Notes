> [!note] Page [5590](zotero://open/library/items/VVUD5H8C?annotation=863JPT4M&page=5590)
>
> Model Input. [@yanTRUSTVLExplainableNews, {p. 5590}]

TRUST-VL 采取跨模态检索，具体来说使用三类证据：
- **直接证据（Direct Evidence）：** 使用文本 \(C_T\) 作为查询，通过图像检索器获取相关性最高的前 \(m\) 个图像证据，再通过图像到文本生成技术，将这些图像转换为文字描述（Caption）。
    
- **反向证据（Inverse Evidence）：** 同时，使用图像 \(C_I\) 作为查询，通过文本检索器获取相关性最高的前 \(n\) 个文本证据。
    
- **上下文证据（Context Evidence）：** 此外，TRUST-VL 还引入了上下文证据，例如维基百科文章或专家标注。这些证据由用户或者下游评测基准提供。
