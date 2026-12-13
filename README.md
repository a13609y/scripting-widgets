# scripting-widgets

Scripting App（iOS）的小组件 / 脚本合集，目录按 Scripting「导入远程脚本」的要求组织：`scripts/<脚本名>/` 内含 `script.json` 与入口文件。

## 一键导入

在 Scripting 里点 **+ → 导入远程脚本**，把下面这条链接贴进去：

```
https://github.com/a13609y/scripting-widgets/tree/main/scripts/Konachan
```

会把 `script.json`、`index.tsx`、`widget.tsx`、`README.md` 一起导入成一个名为 **Konachan** 的脚本。

也可以直接导入整个仓库（会扫描 `scripts/` 下所有脚本）：

```
https://github.com/a13609y/scripting-widgets
```

导入后：主屏幕添加 Scripting 小组件 → 编辑小组件 → Script 选 **Konachan**；参数可留空。
想改设置：在 Scripting 里打开脚本，会进入设置页（`index.tsx`）。

---

## Konachan 动漫图小组件

随机 Konachan 壁纸，支持分级、标签、时段、画幅筛选；移植自 [yandere-widget-lab](https://github.com/a13609y/yandere-widget-lab) 的 Egern 模块 v8.4。

目录：[`scripts/Konachan/`](scripts/Konachan/) · 说明：[scripts/Konachan/README.md](scripts/Konachan/README.md)

文件：

- `scripts/Konachan/script.json` — 脚本元信息（`entry` 指向 `index.tsx`）
- `scripts/Konachan/index.tsx` — 设置页
- `scripts/Konachan/widget.tsx` — 小组件入口

状态和图片存在 Scripting 的 App Group（`konachan-widget/`），按「尺寸 + 小组件参数」分槽；换参数或尺寸不会互相覆盖。

## 目录约定

```
scripts/
  Konachan/
    script.json  元信息与入口
    index.tsx    主 App 入口（设置/预览）
    widget.tsx   小组件入口
    README.md    说明
```
