# Module: chunk

## Table of contents

### Functions

- [default](../wiki/chunk#default-1)

## Functions

### default

▸ **default**<`T`\>(`batch`, `perChunkSize`): `any`[]

Convert a given set of array into an array of the given size
#### Example
```js
import chunk from "@barleyhuman/useless/chunk"

const items = [1,2,3,4,5]
chunk(items,2) // => [[1,2],[3,4],[5]]
```

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Record`<`string`, `unknown`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `batch` | `T`[] |
| `perChunkSize` | `number` |

#### Returns

`any`[]

#### Defined in

[chunk.ts:11](https://github.com/barelyhuman/useless/blob/5da4bad/src/chunk.ts#L11)
