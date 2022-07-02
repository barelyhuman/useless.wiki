# Module: timestringParser

## Table of contents

### Interfaces

- [TimestringParserOptions](../wiki/timestringParser.TimestringParserOptions)

### Functions

- [default](../wiki/timestringParser#default-1)

## Functions

### default

▸ **default**(`timestring`, `options?`): `any`

Parse simple timestrings into date objects based on general formats

**NOTE: Depends on `date-fns`, you'll need to install date-fns**

#### Example

```js
import timestringParser from "@barelyhuman/useless/timestringParser"

timestringParser("00:50:00") //=> 2022-04-14T19:20:00.000Z
timestringParser("00:50:00+0530") //=> 2022-04-14T19:20:00.000Z
timestringParser("00:50:00+0530") //=> 2022-04-14T19:20:00.000Z
timestringParser('00:50:00+05:30') //=> 2022-04-14T19:20:00.000Z
```

If you wish to use a different date or pass in different formats to parse

```js
timestringParser('00:50:00+05:30',{
	refDate: new Date(new Date().setDate(1)),
	formats:["HH:mm:ssxxx"]
})
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `timestring` | `string` |
| `options?` | [`TimestringParserOptions`](../wiki/timestringParser.TimestringParserOptions) |

#### Returns

`any`

#### Defined in

[timestringParser.ts:34](https://github.com/barelyhuman/useless/blob/5da4bad/src/timestringParser.ts#L34)
