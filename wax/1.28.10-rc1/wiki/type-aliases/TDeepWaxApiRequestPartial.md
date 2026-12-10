[@hiveio/wax](../globals) / TDeepWaxApiRequestPartial

# Type Alias: TDeepWaxApiRequestPartial\<T\>

> **TDeepWaxApiRequestPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: TDeepWaxApiRequestPartial<T[P]> }` & `Omit`\<[`TWaxApiRequest`](./TWaxApiRequest)\<`any`, `any`\>, `"params"` \| `"result"`\> : `T`

Defined in: [wasm/lib/detailed/interfaces.ts:1153](https://gitlab.syncad.com/hive/wax/-/blob/a563380aa918b90876f760ddec2c19b8d97d76a5/ts/wasm/lib/detailed/interfaces.ts#L1153)

## Type Parameters

### T

`T`
