[@hiveio/wax](../globals) / IScoredEndpointUp

# Interface: IScoredEndpointUp

Defined in: [wasm/lib/detailed/healthchecker/healthchecker.ts:13](https://gitlab.syncad.com/hive/wax/-/blob/ea6d015c85ba7125b4f0784dfa8cf52628a163bb/ts/wasm/lib/detailed/healthchecker/healthchecker.ts#L13)

## Extends

- [`IHiveEndpointDataBase`](./IHiveEndpointDataBase)

## Properties

### endpointUrl

> **endpointUrl**: `string`

Defined in: [wasm/lib/detailed/healthchecker/endpoint.ts:65](https://gitlab.syncad.com/hive/wax/-/blob/ea6d015c85ba7125b4f0784dfa8cf52628a163bb/ts/wasm/lib/detailed/healthchecker/endpoint.ts#L65)

#### Inherited from

[`IHiveEndpointDataBase`](./IHiveEndpointDataBase).[`endpointUrl`](./IHiveEndpointDataBase#endpointurl)

***

### latencies

> **latencies**: `number`[]

Defined in: [wasm/lib/detailed/healthchecker/healthchecker.ts:18](https://gitlab.syncad.com/hive/wax/-/blob/ea6d015c85ba7125b4f0784dfa8cf52628a163bb/ts/wasm/lib/detailed/healthchecker/healthchecker.ts#L18)

Note: Latencies are listed in a way that the last element is the newest in history

***

### score

> **score**: `number`

Defined in: [wasm/lib/detailed/healthchecker/healthchecker.ts:14](https://gitlab.syncad.com/hive/wax/-/blob/ea6d015c85ba7125b4f0784dfa8cf52628a163bb/ts/wasm/lib/detailed/healthchecker/healthchecker.ts#L14)

***

### up

> **up**: `true`

Defined in: [wasm/lib/detailed/healthchecker/healthchecker.ts:19](https://gitlab.syncad.com/hive/wax/-/blob/ea6d015c85ba7125b4f0784dfa8cf52628a163bb/ts/wasm/lib/detailed/healthchecker/healthchecker.ts#L19)
