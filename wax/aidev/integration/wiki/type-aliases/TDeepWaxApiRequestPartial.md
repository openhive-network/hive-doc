[@hiveio/wax](../globals) / TDeepWaxApiRequestPartial

# Type Alias: TDeepWaxApiRequestPartial\<T\>

> **TDeepWaxApiRequestPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: TDeepWaxApiRequestPartial<T[P]> }` & `Omit`\<[`TWaxApiRequest`](./TWaxApiRequest)\<`any`, `any`\>, `"params"` \| `"result"`\> : `T`

Defined in: [wasm/lib/detailed/interfaces.ts:1153](https://gitlab.syncad.com/hive/wax/-/blob/36c4a1e6ba90b1bb07615cc71acd97c3b807a804/ts/wasm/lib/detailed/interfaces.ts#L1153)

## Type Parameters

### T

`T`
