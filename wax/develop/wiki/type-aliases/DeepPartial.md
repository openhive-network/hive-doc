[@hiveio/wax](../globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [wasm/lib/detailed/formatters/types.ts:5](https://gitlab.syncad.com/hive/wax/-/blob/add434236078ace0b2c56da34d30e95d75dafbf7/ts/wasm/lib/detailed/formatters/types.ts#L5)

## Type Parameters

### T

`T`
