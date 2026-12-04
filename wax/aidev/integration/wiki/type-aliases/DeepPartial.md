[@hiveio/wax](../globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [wasm/lib/detailed/formatters/types.ts:5](https://gitlab.syncad.com/hive/wax/-/blob/1dd6126c668cef8ead46cd799681bf79fbb7ebd5/ts/wasm/lib/detailed/formatters/types.ts#L5)

## Type Parameters

### T

`T`
