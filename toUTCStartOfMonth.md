# Module: toUTCStartOfMonth

## Table of contents

### Functions

- [default](../wiki/toUTCStartOfMonth#default-1)

## Functions

### default

▸ **default**(`date`): `Date`

Get the start of month on UTC

**NOTE: Depends on `date-fns`, you'll need to install date-fns**

#### Example

```js
import toUTCStartOfMonth from "@barelyhuman/useless/toUTCStartOfMonth"

toUTCStartOfMonth(new Date(new Date(2022,3,15).setHours(15,0))) //=> 2022-04-01T00:00:00.000Z
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `date` | `Date` |

#### Returns

`Date`

#### Defined in

[toUTCStartOfMonth.ts:17](https://github.com/barelyhuman/useless/blob/0c7a096/src/toUTCStartOfMonth.ts#L17)
