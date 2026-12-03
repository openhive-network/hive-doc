[@hiveio/wax](../globals) / TRoleKeyToValueMap

# Type Alias: TRoleKeyToValueMap

> **TRoleKeyToValueMap** = \{ \[K in keyof TRolesStruct\]: Omit\<TRolesStruct\[K\], "init" \| "enforceModifications"\> \}

Defined in: [wasm/lib/detailed/complex\_operations/account\_update.ts:25](https://gitlab.syncad.com/hive/wax/-/blob/ea6d015c85ba7125b4f0784dfa8cf52628a163bb/ts/wasm/lib/detailed/complex_operations/account_update.ts#L25)
