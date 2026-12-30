# cv-shadcn-admin

一个 shadcn registry 源仓库。组件写在 `registry/` 下，由 `registry.json` 登记，用 `pnpm run build` 生成可被 `shadcn add` 安装的产物。

## 目录

- `registry.json` 是 registry 清单，每个可安装条目在这里登记。
- `registry/` 放条目的源文件，路径相对 `registry.json`。
- `public/r/` 是构建产物，已加入 `.gitignore`，不要手工修改。

## 命令

```bash
pnpm install        # 安装依赖
pnpm run check      # 校验 registry.json
pnpm run build      # 生成 public/r/
```

## 添加一个条目

1. 在 `registry/` 下新建源文件。
2. 在 `registry.json` 的 `items` 里登记，写明 `name`、`type` 和 `files`。依赖其他条目时写 `registryDependencies`，依赖 npm 包时写 `dependencies`。
3. 运行 `pnpm run check` 和 `pnpm run build`。

字段说明见 [shadcn registry 文档](https://ui.shadcn.com/docs/registry)。
