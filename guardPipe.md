# Module: guardPipe

**Note:** Unlike other utils, this util exports 2 functions, read each example to understand
the usage.

## Table of contents

### Type aliases

- [Operation](../wiki/guardPipe#operation-1)

### Functions

- [guardPipe](../wiki/guardPipe#guardpipe-1)
- [guardPipeLoose](../wiki/guardPipe#guardpipeloose-1)

## Type aliases

### Operation

Ƭ **Operation**: (`data?`: `unknown`) => `Promise`<`boolean`\>

#### Type declaration

▸ (`data?`): `Promise`<`boolean`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `data?` | `unknown` |

##### Returns

`Promise`<`boolean`\>

#### Defined in

[guardPipe.ts:7](https://github.com/barelyhuman/useless/blob/5da4bad/src/guardPipe.ts#L7)

## Functions

### guardPipe

▸ **guardPipe**(...`args`): `Promise`<`Record`<`string`, `boolean`\>\>

Simple pipe styled utility tailored to write structured guards.

You can simply write `const isLoggedIn = await getUser()` and write checks based on each
function and that should scale just fine in most cases.

This to maintain a structure or a train of checks that can be both isolated or dependent
on the previous check.

`guardPipe` is a fail fast pipe which will not trigger any other pipe function
if one of them returns false.
This allows you to write checks without having to (in most cases) add a conditional check
on the properties , (see example below)

#### Example
```ts
import { guardPipe } from "@barelyhuman/useless/guardPipe";

const user = {
  id: 1,
  email: null,
};

async function guards() {
  const steps = await guardPipe(
    async function isLoggedIn() {
      return user ? true : false;
    },
    async function isProfileComplete() {
      return user.email ? true : false;
    },
    async function isPaymentInfoComplete() {
      return user.payment.customerId ? true : false;
    }
  );

  if (!steps.isLoggedIn) {
    navigate("Login");
  }

  if (!steps.isProfileComplete) {
    navigate("UpdateProfile");
  }
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [`Operation`](../wiki/guardPipe#operation-1)[] |

#### Returns

`Promise`<`Record`<`string`, `boolean`\>\>

#### Defined in

[guardPipe.ts:89](https://github.com/barelyhuman/useless/blob/5da4bad/src/guardPipe.ts#L89)

___

### guardPipeLoose

▸ **guardPipeLoose**(...`args`): `Promise`<`Record`<`string`, `boolean`\>\>

Simple pipe styled utility tailored to write structured guards.

`guardPipeLoose` is a straightforward pipe which will continue down the pipes no matter the
result.
when using this, you'll have to make sure you write conditional checks for
each dependent property that you use.

#### Example
```ts
import { guardPipeLoose } from "@barelyhuman/useless/guardPipe";

const user = {
  id: 1,
  email: null,
};

async function guards() {
  const steps = await guardPipeLoose(
    async function isLoggedIn() {
      return user ? true : false;
    },
    async function isProfileComplete() {
      return user?.email ? true : false;
    },
    async function isPaymentInfoComplete() {
      return user.payment?.customerId ? true : false;
    }
  );

  if (!steps.isLoggedIn) {
    navigate("Login");
  }

  if (!steps.isProfileComplete) {
    navigate("UpdateProfile", { userId: 1 });
  }
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | [`Operation`](../wiki/guardPipe#operation-1)[] |

#### Returns

`Promise`<`Record`<`string`, `boolean`\>\>

#### Defined in

[guardPipe.ts:134](https://github.com/barelyhuman/useless/blob/5da4bad/src/guardPipe.ts#L134)
