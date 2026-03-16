# Linux 下构建 Superset Desktop 指南

本文档记录在 Ubuntu 24.04 x86_64 系统上构建 Superset Desktop (Electron) 并打包为 AppImage 过程中遇到的问题及解决方案。

## 环境要求

- Ubuntu 24.04 LTS (x86_64)
- Node.js >= 20（系统自带即可，用于 node-gyp 重编译原生模块）
- bun >= 1.3（项目指定的包管理器，必须安装）
- Python 3, make, g++, cc（编译原生模块所需的工具链）

## 构建步骤总览

```bash
# 1. 安装 bun
curl -fsSL https://bun.sh/install | bash
source ~/.zshrc

# 2. 安装依赖
cd /path/to/superset
bun install

# 3. 编译
cd apps/desktop
bun run clean:dev
bun run generate:icons
bun run compile:app
bun run copy:native-modules
bun run validate:native-runtime

# 4. 为 Electron 重编译原生模块（见下方"问题2"）
cd node_modules/better-sqlite3
npx --yes node-gyp rebuild --target=40.2.1 --arch=x64 --dist-url=https://electronjs.org/headers
cd ../node-pty
npx --yes node-gyp rebuild --target=40.2.1 --arch=x64 --dist-url=https://electronjs.org/headers
cd ../..

# 5. 清理后打包
find node_modules -name "node_gyp_bins" -type d -exec rm -rf {} + 2>/dev/null
rm -f node_modules/@superset/macos-process-metrics/build/Release/macos_process_metrics.node
rm -f node_modules/@superset/macos-process-metrics/build/Release/obj.target/macos_process_metrics.node

# 临时禁用 npmRebuild 后打包（见下方"问题1"）
# 需要将 electron-builder.ts 中 npmRebuild 改为 false
CSC_IDENTITY_AUTO_DISCOVERY=false bunx electron-builder --config electron-builder.ts --linux --x64 --publish never
# 打包完成后将 npmRebuild 改回 true

# 6. 产物位于 release/superset-<version>-x86_64.AppImage
```

## 遇到的问题

### 问题 1：`@electron/rebuild` 在 bun 环境下崩溃

**现象：** electron-builder 执行 `@electron/rebuild` 重编译原生模块时报错：

```
The "paths[0]" argument must be of type string. Received undefined
at NodeGyp.rebuildModule (node-gyp.js:91)
```

**根因：** `@electron/rebuild` 源码中使用了 `import.meta.dirname`（`cli.js:73` 和 `node-gyp.js:91`），该属性在 bun 的 `.bun/` store 路径结构下返回 `undefined`。即使用 Node.js 运行 CLI 入口，因为文件物理路径在 `node_modules/.bun/` 内，`import.meta.dirname` 仍然可能出问题。

**解决方案：**
1. 在 `electron-builder.ts` 中将 `npmRebuild` 设为 `false` 跳过自动重编译
2. 手动用 `node-gyp` 对着 Electron 头文件重编译需要的原生模块（见问题 2）
3. 打包完毕后将 `npmRebuild` 改回 `true`

### 问题 2：原生模块 ABI 版本不匹配（NODE_MODULE_VERSION 137 vs 143）

**现象：** 运行 AppImage 时报错：

```
Error: The module '.../better_sqlite3.node'
was compiled against a different Node.js version using
NODE_MODULE_VERSION 137. This version of Node.js requires
NODE_MODULE_VERSION 143.
```

**根因：** 因为跳过了 `npmRebuild`（问题 1），`better-sqlite3` 和 `node-pty` 等原生模块仍然是 bun install 时用系统 Node.js（ABI 137）编译的预构建版本，而 Electron 40.2.1 需要 ABI 143。

**解决方案：** 在打包前手动为 Electron 重编译这两个模块：

```bash
cd apps/desktop/node_modules/better-sqlite3
npx --yes node-gyp rebuild --target=40.2.1 --arch=x64 --dist-url=https://electronjs.org/headers

cd ../node-pty
npx --yes node-gyp rebuild --target=40.2.1 --arch=x64 --dist-url=https://electronjs.org/headers
```

> 注意：`--target` 的值需要与 `apps/desktop/package.json` 中 `devDependencies.electron` 的版本一致。

其他原生模块（`@parcel/watcher`, `@ast-grep/napi`, `libsql`）使用 N-API，ABI 稳定，不需要重编译。

### 问题 3：`node_gyp_bins/python3` 符号链接指向系统路径

**现象：** electron-builder 打包时报错：

```
Cannot copy file [.../node-pty/build/node_gyp_bins/python3]
symlinked to file [/usr/bin/python3.12] outside the package
to a system or unsafe path
```

**根因：** `node-gyp rebuild` 后会在 `build/node_gyp_bins/` 目录下创建指向系统 Python 的符号链接。electron-builder 拒绝将指向系统路径外部的符号链接打入 asar 包。

**解决方案：** 打包前删除所有 `node_gyp_bins` 目录（它们是 node-gyp 构建时的临时产物，运行时不需要）：

```bash
find apps/desktop/node_modules -name "node_gyp_bins" -type d -exec rm -rf {} + 2>/dev/null
```

### 问题 4：`@superset/macos-process-metrics` 导致 Segmentation Fault

**现象：** AppImage 启动后，数据库初始化成功，随即 segfault（exit code 139）：

```
[local-db] Migrations complete
[1] 3796161 segmentation fault (core dumped) superset
```

**根因：** `@superset/macos-process-metrics` 是 macOS 专用的原生模块。在 Linux 上 `bun install` 的 postinstall 阶段，`electron-builder install-app-deps` 使用系统 Node.js 18 编译了它，导致其动态链接了 `libnode.so.109`（Node.js 18 的 ABI）。

当 Electron（ABI 143）通过 `dlopen` 加载这个 `.node` 文件时，动态链接器将 `libnode.so.109` 拉入进程空间，与 Electron 自带的 V8 引擎产生符号冲突，直接在 native 层面 segfault。代码中虽然有 `try/catch`：

```typescript
try {
    nativeMetrics = require("@superset/macos-process-metrics");
} catch {
    // Native addon unavailable
}
```

但 segfault 发生在 `dlopen` 的 C 层面，JS 层的异常捕获无法拦截。

**解决方案：** 打包前删除该模块的 `.node` 二进制文件，使 `require()` 抛出可捕获的 JS 异常：

```bash
rm -f apps/desktop/node_modules/@superset/macos-process-metrics/build/Release/macos_process_metrics.node
rm -f apps/desktop/node_modules/@superset/macos-process-metrics/build/Release/obj.target/macos_process_metrics.node
```

**诊断过程：** 使用 `gdb -batch -ex "run --no-sandbox" -ex "bt" ./@supersetdesktop` 捕获崩溃堆栈，发现崩溃来自 `/lib/x86_64-linux-gnu/libnode.so.109`，再通过 `ldd` 检查所有 `.node` 文件的动态链接依赖，定位到 `macos_process_metrics.node` 链接了系统 `libnode.so.109`。

## 快速安装到系统 PATH

```bash
mkdir -p ~/.local/bin
ln -sf /path/to/superset/apps/desktop/release/superset-<version>-x86_64.AppImage ~/.local/bin/superset

# 确保 ~/.local/bin 在 PATH 中（通常 Ubuntu 默认配置了）
# 然后在终端输入 superset 即可启动
```
