# Module: asyncSerial

`asyncSerial` is a serial promise execution solution that runs the given mapFunction on
 each given item of an iterable(array,array of object, maps, etc)

#### Usecase

This is generally used for cases where you are working a memory intensive task
and running all promises parallely would lead to running out of memory (`Promise.all`)
in such cases it's easier to limit the execution context.

Unlike [p-map](https://github.com/sindresorhus/p-map), asyncSerial runs the given batch
in chunks and not in a windowed fashion. Meaning, `p-map` would make sure there's always
a certain amount of promises running thus using a windowed approach, on the other hand
asyncSerial uses batches, so it'll pick up the next batch after the first one has completed.

There's close to no performance difference in both approaches, just stating the difference

#### Example

 ```js
import asyncSerial from "@barelyhuman/useless/asyncSerial"

const batchToProcess = [{userId:1},{userId:2},{userId:3}]

function fetchUsersData(){
 const userData = await asyncSerial(batchToProcess,async (item)=> {
		return await fetchUserById(item.userId)
	} ,{limit:2})

 console.log({userData}) // {userData:[ //....data of each userId ]}

}
```

## Table of contents

### Interfaces

- [Options](../wiki/asyncSerial.Options)

### Type aliases

- [MapFunction](../wiki/asyncSerial#mapfunction-1)

### Functions

- [default](../wiki/asyncSerial#default-1)

## Type aliases

### MapFunction

Ƭ **MapFunction**<`T`\>: (`value`: `T`, `index`: `number`, `source`: `T`[]) => `Promise`<`unknown`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Type declaration

▸ (`value`, `index`, `source`): `Promise`<`unknown`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |
| `index` | `number` |
| `source` | `T`[] |

##### Returns

`Promise`<`unknown`\>

#### Defined in

[asyncSerial.ts:37](https://github.com/barelyhuman/useless/blob/3e4165e/src/asyncSerial.ts#L37)

## Functions

### default

▸ **default**<`T`\>(`iterable`, `mapFunc`, `options?`): `Promise`<`unknown`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `unknown` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `iterable` | `Iterable`<`T`\> |
| `mapFunc` | [`MapFunction`](../wiki/asyncSerial#mapfunction-1)<`T`\> |
| `options` | [`Options`](../wiki/asyncSerial.Options) |

#### Returns

`Promise`<`unknown`\>

#### Defined in

[asyncSerial.ts:47](https://github.com/barelyhuman/useless/blob/3e4165e/src/asyncSerial.ts#L47)
