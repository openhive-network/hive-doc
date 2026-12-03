[@hiveio/wax](../globals) / TRoleKeyToValueMap

# Type Alias: TRoleKeyToValueMap

> **TRoleKeyToValueMap** = \{ \[K in keyof TRolesStruct\]: Omit\<TRolesStruct\[K\], "init" \| "enforceModifications"\> \}

Defined in: [wasm/lib/detailed/complex\_operations/account\_update.ts:25](https://gitlab.syncad.com/hive/wax/-/blob/be1e30fad1601e0dd4f0dc836452f6aaa1290b91/ts/wasm/lib/detailed/complex_operations/account_update.ts#L25)
