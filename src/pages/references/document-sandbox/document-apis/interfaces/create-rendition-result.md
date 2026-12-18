---
hideEditInGitHub: true
---

[**@express-document-sdk**](../overview.md)

<HorizontalLine />

# Interface: CreateRenditionResult

An interface for the result of [VisualNode.createRendition](../classes/visual-node.md#createrendition).

## Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| `blob` | `Blob` | The PNG or JPEG data for the rendition. |
| `drawBoundsGlobal?` | [`Rect`](rect.md) | The bounds of the rendition in the global coordinate space. This may be larger than the [VisualNode.boundsLocal](../classes/visual-node.md#boundslocal) due to rotations, borders, filters, or other effects. Only provided if the [VisualNode](../classes/visual-node.md) is not orphaned. |
