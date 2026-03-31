# base-config 插件源码说明

这个仓库是一个已发布到 VS Code 插件市场的源码工作区。  
其中 ** 快速根据base-on-ui组件生成代码 ** 的插件工程位于 `base-config/` 目录，根目录主要用于承载仓库与调试文件。

## 项目定位

`base-config` 是一个 **Snippets 类型** 的 VS Code 插件，不包含自定义命令、Webview 或运行时代码。  
插件作用是在 `.vue` 文件中，通过输入前缀快速生成 Base UI 风格的模板代码，当前提供：

- `baseForm`：生成表单页面模板
- `baseTable`：生成列表/表格页面模板

## 代码结构（按职责）

- `base-config/package.json`
  - 插件清单（manifest），定义插件名称、版本、发布者、兼容 VS Code 版本
  - 通过 `contributes.snippets` 把 `vue` 语言与 `./snippets/snippets.json` 绑定
- `base-config/snippets/snippets.json`
  - 核心业务文件，定义所有 snippet 的 `prefix`、`body`、`description`
  - `body` 是数组形式，每一项对应最终插入代码的一行
- `base-config/.vscodeignore`
  - 控制打包到 `.vsix` 时排除的文件（例如 `.vscode`、快速开始文档）
- `base-config/CHANGELOG.md`
  - 版本变更记录（目前为初始发布）
- `base-config/README.md`
  - 面向插件使用者的说明文档
- `test.vue`
  - 本地验证 snippet 展开效果的示例文件（非插件运行必需）

## 运行机制（从输入到展开）

1. 在 `.vue` 文件中输入 `baseForm` 或 `baseTable`
2. VS Code 的 IntelliSense 根据 `package.json` 中的 snippets 声明加载配置
3. 命中 `snippets/snippets.json` 中对应 `prefix`
4. 按 `Tab`/`Enter` 后插入 `body` 中定义的模板
5. 光标跳转到 `$0` 占位位置，便于继续补充业务代码

## 两个模板的内容意图

### `baseForm`

- 生成基于 `BaseFormMini` 的页面骨架（`template + script setup + style`）
- 内置 `config`（标签宽度、布局、表单项）
- 演示常见组件类型：`input`、`switch`、`select`、`date`
- 预留提交函数 `handleSubmit`，并将光标停在函数体内

### `baseTable`

- 生成 `BaseSearch + BaseTable` 的标准列表页结构
- 内置搜索项、表头定义、分页参数与列表查询方法
- 提供删除动作插槽示例与搜索/分页联动逻辑
- 预留 `getList` 查询实现位置（`$0`）

## 如何扩展这个插件

如果要新增 snippet（例如 `baseDialog`）：

1. 编辑 `base-config/snippets/snippets.json`，新增一个对象
2. 设置唯一 `prefix` 和 `description`
3. 在 `body` 中按行填写模板代码
4. 在 VS Code 中重新加载窗口验证补全
5. 更新 `CHANGELOG.md` 与版本号后再发布

## 小结

这个项目的设计很轻量：  
**所有核心能力都来自 snippet 配置本身**，维护成本低、发布路径清晰，适合持续沉淀团队常用的 Base UI 页面模板。
