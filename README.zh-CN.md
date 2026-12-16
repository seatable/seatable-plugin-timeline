# seatable-plugin-timeline

[English](README.md)

时间线是 SeaTable Base 插件，用条形区块展示子表视图中的记录。每条记录从开始日期起，根据结束日期或持续天数确定展示区间。

- 新建、重命名、排序和删除时间线视图。每个时间线视图的配置保存在当前 Base 的插件设置中。
- 在日、周、月、季度和年五种时间刻度之间切换。可选择区块的标签字段，并按行颜色或单选字段着色。
- 将指定日期范围的时间线导出为 PNG 图片。

## 本地开发

### 安装与配置

准备一个浏览器能够访问的 SeaTable 测试 Base，并为它创建一个有读写权限的 API Token，以便保存时间线设置。在测试 Base 中准备一个子表视图，确保开始和结束日期列可见，并且至少有一条记录填好了这两个日期。

在仓库根目录安装锁定的依赖，并复制[本地配置模板](src/setting.local.dist.js)。复制命令会保留已有的本地配置。

```sh
npm ci
cp -n src/setting.local.dist.js src/setting.local.js
```

编辑 `src/setting.local.js`，填入测试 Base 的信息。Git 会忽略这个文件。

```js
export default {
  APIToken: '<base-api-token>',
  server: 'https://seatable.example.com',
  workspaceID: '1',
  dtableName: 'Timeline Test',
  lang: 'zh-cn',
};
```

| 配置项 | 用途 |
| --- | --- |
| `APIToken` | 为测试 Base 创建的 API Token。 |
| `server` | SeaTable 实例的根地址，包含协议和必要的端口。 |
| `workspaceID` | Base 所在工作空间的 ID，填写字符串。 |
| `dtableName` | 工作空间中显示的 Base 名称。来源子表和视图在插件中选择。 |
| `lang` | 插件界面语言。可选值为 `de`、`en`、`es`、`fr`、`pt`、`ru` 和 `zh-cn`。 |
| `loadVerbose` | 可选。设为 `false` 可关闭本地配置加载成功时的控制台提示。 |

[本地开发入口](src/index.js)加载本地配置，并通过 SeaTable SDK 连接到测试 Base。[生产入口](src/entry.js)向 SeaTable 注册时间线插件，并使用浏览器中已打开的 Base。

### 启动与验证

```sh
npm start
```

打开终端中显示的本地地址，默认为 `http://localhost:3000`。如需更换端口，可执行 `PORT=3001 npm start`。

在插件的**设置**中选择来源**子表**和**视图**，再为**开始日期**和**结束日期**选择对应的测试日期列。将时间线移到测试记录所在的日期，确认对应的区块已显示。验证导出时，点击下载按钮，选取包含该记录的日期范围，再点击**导出**。确认下载的 PNG 图片包含该区块。

### 更新翻译

修改 [`public/locale/`](public/locale/) 下的翻译源 JSON 文件后，执行以下命令重新生成 `src/locale/lang/` 中的运行时翻译文件。

```sh
npm run translate
```

## 测试

```sh
npm test -- --watchAll=false
```

目前 Jest 只有一个占位测试。请按上面的步骤在测试 Base 中验证时间线显示和图片导出。

## 构建与安装

```sh
# 将生产构建产物输出到 build/
npm run build

# 清空 plugin-zip/，重新构建并生成 timeline-<version>.zip
npm run build-plugin
```

ZIP 文件名取自 [`plugin-config/info.json`](plugin-config/info.json) 中的插件名称和版本号。发布新版本时，同步更新该文件、[`package.json`](package.json) 和 [`package-lock.json`](package-lock.json) 中的版本号。

通过 SeaTable 的插件管理上传 ZIP，然后在已启用插件的 Base 中打开**时间线**。

## 插件目录结构

```text
config/           Webpack 和开发服务器配置
plugin-config/    插件元数据和图标
public/           本地开发资源和翻译源 JSON 文件
scripts/          开发、构建、打包和翻译脚本
src/
  app.js         管理时间线视图并加载 Base 数据
  timeline.js    时间刻度、日期导航和图片导出
  components/    时间线设置、表格、工具栏和弹窗
  locale/        运行时翻译
  model/         时间线事件、行、分组和视图
  entry.js       插件在 SeaTable 中的入口
  index.js       本地开发入口
tests/           Jest 测试配置和占位测试
build/           生成的生产构建产物（Git 忽略）
plugin-zip/      生成的插件 ZIP（Git 忽略）
```
