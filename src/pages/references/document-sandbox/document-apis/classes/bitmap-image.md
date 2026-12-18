---
hideEditInGitHub: true
---

[**@express-document-sdk**](../overview.md)

<HorizontalLine />

# Class: BitmapImage

Represents a bitmap image resource. Use [Editor.loadBitmapImage](editor.md#loadbitmapimage) to create a BitmapImage, and then [Editor.createImageContainer](editor.md#createimagecontainer)
to display it in the document by creating a MediaContainerNode structure. To get the BitmapImage of an image that is already
in the document, use [ImageRectangleNode.fetchBitmapImage](image-rectangle-node.md#fetchbitmapimage).

## Constructors

### Constructor

```ts
new BitmapImage(): BitmapImage;
```

#### Returns

`BitmapImage`

#### Inherited from

```ts
ProxyLiveObject.constructor
```

## Accessors

### width

#### Get Signature

```ts
get width(): number;
```

Original width of the bitmap in pixels.

##### Returns

`number`

<HorizontalLine />

### height

#### Get Signature

```ts
get height(): number;
```

Original height of the bitmap in pixels.

##### Returns

`number`

## Methods

### data()

```ts
data(): Promise<Blob>;
```

Fetches the bitmap data as a Blob. Waits up to 1 minute for the bitmap to be available if necessary.

#### Returns

`Promise`&lt;`Blob`&gt;
