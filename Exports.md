# @barelyhuman/useless

## Table of contents

### Functions

- [asyncPipe](../wiki/Exports#asyncpipe-1)
- [chunk](../wiki/Exports#chunk-1)
- [createExecTime](../wiki/Exports#createexectime-1)
- [timestringParser](../wiki/Exports#timestringparser-1)
- [toTitle](../wiki/Exports#totitle-1)
- [toUTCEndOfMonth](../wiki/Exports#toutcendofmonth-1)
- [toUTCStartOfMonth](../wiki/Exports#toutcstartofmonth-1)

## Functions

### asyncPipe

▸ **asyncPipe**(...`args`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `Operation`[] |

#### Returns

`Promise`<`any`\>

#### Defined in

[asyncPipe.ts:3](https://github.com/barelyhuman/useless/blob/b913fc1/src/asyncPipe.ts#L3)

___

### chunk

▸ **chunk**(`batch`, `perChunkSize`): `any`[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `batch` | `any`[] |
| `perChunkSize` | `number` |

#### Returns

`any`[]

#### Defined in

[chunk.ts:1](https://github.com/barelyhuman/useless/blob/b913fc1/src/chunk.ts#L1)

___

### createExecTime

▸ **createExecTime**(`options`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Options` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `__endTime` | `any` |
| `__label` | `string` |
| `__startTime` | `any` |
| `end` | () => `void` |
| `start` | () => `void` |

#### Defined in

[createExecTime.ts:7](https://github.com/barelyhuman/useless/blob/b913fc1/src/createExecTime.ts#L7)

___

### timestringParser

▸ **timestringParser**(`timestring`, `refDate?`): `Date`

#### Parameters

| Name | Type |
| :------ | :------ |
| `timestring` | `string` |
| `refDate` | `Date` |

#### Returns

`Date`

#### Defined in

[timestringParser.ts:3](https://github.com/barelyhuman/useless/blob/b913fc1/src/timestringParser.ts#L3)

___

### toTitle

▸ **toTitle**(`toConvert`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `toConvert` | `string` |

#### Returns

`string`

#### Defined in

[toTitle.ts:1](https://github.com/barelyhuman/useless/blob/b913fc1/src/toTitle.ts#L1)

___

### toUTCEndOfMonth

▸ **toUTCEndOfMonth**(`date`): `Date`

#### Parameters

| Name | Type |
| :------ | :------ |
| `date` | `Date` |

#### Returns

`Date`

#### Defined in

[toUTCEndOfMonth.ts:3](https://github.com/barelyhuman/useless/blob/b913fc1/src/toUTCEndOfMonth.ts#L3)

___

### toUTCStartOfMonth

▸ **toUTCStartOfMonth**(`date`): `Date`

#### Parameters

| Name | Type |
| :------ | :------ |
| `date` | `Date` |

#### Returns

`Date`

#### Defined in

[toUTCStartOfMonth.ts:3](https://github.com/barelyhuman/useless/blob/b913fc1/src/toUTCStartOfMonth.ts#L3)
