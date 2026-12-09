[@hiveio/wax](../globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [wasm/lib/detailed/formatters/types.ts:5](https://gitlab.syncad.com/hive/wax/-/blob/62753772d117bc2750c3fdd9b0a898c371b91293/ts/wasm/lib/detailed/formatters/types.ts#L5)

## Type Parameters

### T

`T`
