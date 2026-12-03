[@hiveio/wax](../globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [wasm/lib/detailed/formatters/types.ts:5](https://gitlab.syncad.com/hive/wax/-/blob/2d4884d700568fc50f58ae6b12e6e5ec7bef44a9/ts/wasm/lib/detailed/formatters/types.ts#L5)

## Type Parameters

### T

`T`
