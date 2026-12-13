# scripting-widgets

Scripting App（iOS）的小组件 / 脚本合集。每个目录是一份可直接放进 Scripting 脚本工程的完整源码。

## Konachan 动漫图小组件

随机 Konachan 壁纸，支持分级、标签、时段、画幅筛选；移植自 [yandere-widget-lab](https://github.com/a13609y/yandere-widget-lab) 的 Egern 模块 v8.4。

目录：[`konachan/`](konachan/) · 说明：[konachan/README.md](konachan/README.md)

文件：

- `konachan/widget.tsx` — 小组件入口（必需）
- `konachan/index.tsx` — 设置页
- `konachan/script.json` — 脚本元信息

### 安装

1. Scripting 里新建脚本（例如「Konachan 动漫图」）。
2. 把上面三个文件放进该脚本目录（可在 Scripting 内新建/粘贴，或用文件 App 复制到 Scripting 的脚本目录）。
3. 主屏幕添加 Scripting 小组件 → 长按 → 编辑小组件 → 选择这个脚本。
4. 想改设置：在 Scripting 里打开脚本，进入设置页；改完点「保存并刷新小组件」。

> 状态和图片存在 Scripting 的 App Group（`konachan-widget/`），按「尺寸 + 小组件参数」分槽；换参数或尺寸不会互相覆盖。

## 目录约定

```
<脚本名>/
  widget.tsx   小组件入口
  index.tsx    主 App 入口（设置/预览）
  script.json  元信息
  README.md    说明
```
