# Module: toUTCEndOfMonth

## Table of contents

### Functions

- [default](../wiki/toUTCEndOfMonth#default-1)

## Functions

### default

▸ **default**(`date`): `Date`

Get the end of month on UTC

**NOTE: Depends on `date-fns`, you'll need to install date-fns**

#### Example

```js
import toUTCEndOfMonth from "@barelyhuman/useless/toUTCEndOfMonth"

toUTCEndOfMonth(new Date(new Date(2022,3,15).setHours(15,0))) //=> 2022-04-30T23:59:59.999Z
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `date` | `Date` |

#### Returns

`Date`

#### Defined in

[toUTCEndOfMonth.ts:17](https://github.com/barelyhuman/useless/blob/3e4165e/src/toUTCEndOfMonth.ts#L17)
