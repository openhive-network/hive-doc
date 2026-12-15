[@hiveio/wax](../globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [wasm/lib/detailed/formatters/types.ts:5](https://gitlab.syncad.com/hive/wax/-/blob/282ca9fa5a3e788c117f4677261d1ac084fd0077/ts/wasm/lib/detailed/formatters/types.ts#L5)

## Type Parameters

### T

`T`
