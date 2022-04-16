# Module: asyncPipe

## Table of contents

### Functions

- [default](../wiki/asyncPipe#default-1)

## Functions

### default

▸ **default**(...`args`): `Promise`<`any`\>

#### Example
```js
import asyncPipe from "@barelyhuman/useless/asyncPipe";

const profileDetails = await asyncPipe(
 async function getProfile(){
   return await getProfileFromAPI(id)
 },
 async function combineName(){
   // combine 2 fields where one can be null
   data.fullName = [data.firstName,data.lastName].filter(x=>x).join(" ");
   return data
 }
)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `Operation`[] |

#### Returns

`Promise`<`any`\>

#### Defined in

[asyncPipe.ts:20](https://github.com/barelyhuman/useless/blob/997ddd1/src/asyncPipe.ts#L20)
