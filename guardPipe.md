# Module: guardPipe

## Table of contents

### Functions

- [guardPipe](../wiki/guardPipe#guardpipe-1)
- [guardPipeLoose](../wiki/guardPipe#guardpipeloose-1)

## Functions

### guardPipe

▸ **guardPipe**(...`args`): `Promise`<`Record`<`string`, `boolean`\>\>

**Note:** Unlike other utils, this util exports 2 functions, read each example to understand
the usage.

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
| `...args` | `Operation`[] |

#### Returns

`Promise`<`Record`<`string`, `boolean`\>\>

#### Defined in

[guardPipe.ts:85](https://github.com/barelyhuman/useless/blob/997ddd1/src/guardPipe.ts#L85)

___

### guardPipeLoose

▸ **guardPipeLoose**(...`args`): `Promise`<`Record`<`string`, `boolean`\>\>

*Note:** Unlike other utils, this util exports 2 functions, read each example to understand
the usage.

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
| `...args` | `Operation`[] |

#### Returns

`Promise`<`Record`<`string`, `boolean`\>\>

#### Defined in

[guardPipe.ts:133](https://github.com/barelyhuman/useless/blob/997ddd1/src/guardPipe.ts#L133)
