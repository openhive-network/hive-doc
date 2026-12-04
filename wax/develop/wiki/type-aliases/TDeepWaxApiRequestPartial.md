[@hiveio/wax](../globals) / TDeepWaxApiRequestPartial

# Type Alias: TDeepWaxApiRequestPartial\<T\>

> **TDeepWaxApiRequestPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: TDeepWaxApiRequestPartial<T[P]> }` & `Omit`\<[`TWaxApiRequest`](./TWaxApiRequest)\<`any`, `any`\>, `"params"` \| `"result"`\> : `T`

Defined in: [wasm/lib/detailed/interfaces.ts:1153](https://gitlab.syncad.com/hive/wax/-/blob/cf46e6d2ebe9d731b70ec6e48b243ee75890fbf4/ts/wasm/lib/detailed/interfaces.ts#L1153)

## Type Parameters

### T

`T`
