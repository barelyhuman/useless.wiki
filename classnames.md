# Module: classnames

## Table of contents

### Functions

- [default](../wiki/classnames#default-1)

## Functions

### default

▸ **default**(...`args`): `string`

Convert a given string of classname , or conditional objects, convert them
to a single classlist string

 #### Example
```js
 import classnames from "@barelyhuman/useless/classnames"
 classnames("input",{active: isActive}) //=> "input" || "input active" (if `isActive` is true)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | (`string` \| `object`)[] |

#### Returns

`string`

#### Defined in

[classnames.ts:11](https://github.com/barelyhuman/useless/blob/941e4bd/src/classnames.ts#L11)
