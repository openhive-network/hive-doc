[@hiveio/wax](../globals) / TDeepWaxApiRequestPartial

# Type Alias: TDeepWaxApiRequestPartial\<T\>

> **TDeepWaxApiRequestPartial**\<`T`\> = `T` *extends* `object` ? `{ [P in keyof T]?: TDeepWaxApiRequestPartial<T[P]> }` & `Omit`\<[`TWaxApiRequest`](./TWaxApiRequest)\<`any`, `any`\>, `"params"` \| `"result"`\> : `T`

Defined in: [wasm/lib/detailed/interfaces.ts:1153](https://gitlab.syncad.com/hive/wax/-/blob/be1e30fad1601e0dd4f0dc836452f6aaa1290b91/ts/wasm/lib/detailed/interfaces.ts#L1153)

## Type Parameters

### T

`T`
