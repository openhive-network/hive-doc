[@hiveio/wax](../globals) / DeepPartial

# Type Alias: DeepPartial\<T\>

> **DeepPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: DeepPartial<T[P]> }` : `T`

Defined in: [wasm/lib/detailed/formatters/types.ts:5](https://gitlab.syncad.com/hive/wax/-/blob/fcf27230aa851cf1378d9062abebdfecc666a7b2/ts/wasm/lib/detailed/formatters/types.ts#L5)

## Type Parameters

### T

`T`
