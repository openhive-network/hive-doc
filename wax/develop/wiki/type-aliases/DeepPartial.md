[@hiveio/wax](../globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [wasm/lib/detailed/formatters/types.ts:5](https://gitlab.syncad.com/hive/wax/-/blob/cf46e6d2ebe9d731b70ec6e48b243ee75890fbf4/ts/wasm/lib/detailed/formatters/types.ts#L5)

## Type Parameters

### T

`T`
