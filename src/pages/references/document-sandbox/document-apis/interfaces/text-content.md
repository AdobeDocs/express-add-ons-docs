---
hideEditInGitHub: true
---

[**@express-document-sdk**](../overview.md)

<HorizontalLine />

# Interface: TextContent

The values yielded by [VisualNode.allTextContent](../classes/visual-node.md#alltextcontent) and [ActivePageNode.allTextContent](../classes/active-page-node.md#alltextcontent).

## Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| `textContentModel` | [`TextContentModel`](../classes/text-content-model.md) | The text content model that the visible ranges and visible text below belong to. |
| `visibleRanges` | [`TextRange`](text-range.md)[] | An unsorted list of the subranges of the related text content model that are visible within the node. Since a single text content model can be displayed across multiple TextNode "frames", any of which could be outside of the node, the union of all the subranges in this value may still be a subset of the total range. |
| `visibleText` | `string`[] | An unsorted list of the parts of the related text content model that are visible within the node. Since a single text content model can be displayed across multiple TextNode "frames", any of which could be outside of the node, the union of all the text in this value may still be a subset of the total text. |
