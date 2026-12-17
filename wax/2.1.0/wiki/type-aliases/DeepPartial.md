[@hiveio/wax](../globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [wasm/lib/detailed/formatters/types.ts:5](https://gitlab.syncad.com/hive/wax/-/blob/6ec4f0b3cbd5134a0f6174a1a61bf17240235c31/ts/wasm/lib/detailed/formatters/types.ts#L5)

## Type Parameters

### T

`T`
