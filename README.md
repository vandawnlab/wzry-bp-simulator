# 王者荣耀模拟 BP 平台 · 2026 KPL & 巅峰赛

一个纯前端的「王者荣耀」模拟 BP（Ban & Pick）工具，单文件实现，打开即用。

## 在线访问

启用 GitHub Pages 后：`https://<你的用户名>.github.io/bp-2026-kpl/`

## 功能

- KPL 赛制 / 巅峰赛制切换，支持模拟双方 Ban & Pick 流程
- 英雄池筛选与分路（对抗路 / 中路 / 发育路 / 打野 / 游走）分类
- 实时阵容分析：伤害构成、控制链、开团能力等指标可视化
- 对局数据图表（Chart.js 渲染）

## 技术栈

| 项目 | 说明 |
| --- | --- |
| 结构与样式 | 单文件 HTML + 内联 CSS |
| UI 框架 | Tailwind CSS 3.4（CDN） |
| 图表 | Chart.js 4.4（CDN） |
| 字体 | Inter（Google Fonts） |

> 依赖均通过 CDN 加载，本地打开需要联网。

## 本地运行

直接双击 `index.html`，或在目录下起一个静态服务器：

```bash
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 目录

```
bp-2026-kpl/
├── index.html   # 全部逻辑与样式
└── README.md
```

## 免责声明

本项目为学习与娱乐用途的模拟工具，与腾讯 / 天美工作室群无关联。游戏内英雄、皮肤及相关素材版权归原权利方所有。
