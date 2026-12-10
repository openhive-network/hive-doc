[@hiveio/wax](../globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [wasm/lib/detailed/formatters/types.ts:5](https://gitlab.syncad.com/hive/wax/-/blob/a563380aa918b90876f760ddec2c19b8d97d76a5/ts/wasm/lib/detailed/formatters/types.ts#L5)

## Type Parameters

### T

`T`
