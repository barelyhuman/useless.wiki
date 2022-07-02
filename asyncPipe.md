# Module: asyncPipe

`asyncPipe` is a pipe styled utility but with a slight difference from
the pipe functions you have in functional languages

The source of the pipe is always a promise and the data is then passed
like you were writing a promise chain, just that it's easier to compose
functions like this.

Your next function always gets data from the previous one so make sure you write
the helper functions with that in mind

## Table of contents

### Type aliases

- [Operation](../wiki/asyncPipe#operation-1)

### Functions

- [default](../wiki/asyncPipe#default-1)

## Type aliases

### Operation

Ƭ **Operation**: (`data?`: `unknown`) => `Promise`<`unknown`\>

#### Type declaration

▸ (`data?`): `Promise`<`unknown`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `data?` | `unknown` |

##### Returns

`Promise`<`unknown`\>

#### Defined in

[asyncPipe.ts:15](https://github.com/barelyhuman/useless/blob/5da4bad/src/asyncPipe.ts#L15)

## Functions

### default

▸ **default**(...`args`): `Promise`<`unknown`\>

#### Example
```js
import asyncPipe from "@barelyhuman/useless/asyncPipe";

const profileDetails = await asyncPipe(
 async function getProfile(){
   return await getProfileFromAPI(id)
 },
 async function combineName(data){
   // combine 2 fields where one can be null
   data.fullName = [data.firstName,data.lastName].filter(x=>x).join(" ");
   return data
 }
)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [`Operation`](../wiki/asyncPipe#operation-1)[] |

#### Returns

`Promise`<`unknown`\>

#### Defined in

[asyncPipe.ts:34](https://github.com/barelyhuman/useless/blob/5da4bad/src/asyncPipe.ts#L34)
