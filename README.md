# Turbopack: React Compiler fails with pnpm global virtual store

`experimental.turbopackDetectGlobalVirtualStore` lets Turbopack find `next` in pnpm's global
virtual store, but with `reactCompiler: true` the build fails:

```
TurbopackInternalError: Failed to write app endpoint /page
- failed to resolve relative path for react compiler plugin
```

```sh
pnpm install   # pnpm 12.26.0 via packageManager; pnpm-workspace.yaml sets virtualStoreType: global
pnpm build
```

Set `reactCompiler: false` in `next.config.mjs` and the build passes.
