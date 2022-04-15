# Module: chunk

## Table of contents

### Functions

- [default](../wiki/chunk#default-1)

## Functions

### default

▸ **default**(`batch`, `perChunkSize`): `any`[]

Convert a given set of array into an array of the given size
#### Example
```js
import chunk from "@barleyhuman/useless/chunk"

const items = [1,2,3,4,5]
chunk(items,2) // => [[1,2],[3,4],[5]]
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `batch` | `any`[] |
| `perChunkSize` | `number` |

#### Returns

`any`[]

#### Defined in

[chunk.ts:11](https://github.com/barelyhuman/useless/blob/8a20a5f/src/chunk.ts#L11)
