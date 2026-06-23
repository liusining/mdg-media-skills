# AI 拆解马督工文章

本仓库当前主要用于分析马督工的文章内容，并提供两个 Skill：

- `madugong-content-analyzer`：分析本地 Markdown 文章的叙事结构、逻辑深度和选题成立原因。
- `madugong-topic-evaluator`：判断一个自媒体选题是否值得做，并给出重构建议。

## 已有分析报告

已有报告与原文同目录，仅文件名后缀不同：

| 类型 | 路径 |
|---|---|
| 原文 | `btnews/1001_1100/btnews_1039.md` |
| 报告 | `btnews/1001_1100/btnews_1039.madugong-analysis.md` |

近期分析报告：

- [第 1069 期 · 监督政府（黄岩区人大投票否决政府项目）](btnews/1001_1100/btnews_1069.madugong-analysis.md)
- [第 1068 期 · 散户炒美股 试验结束了](btnews/1001_1100/btnews_1068.madugong-analysis.md)
- [第 1067 期 · 欧盟和中国，都要反"地方"保护主义](btnews/1001_1100/btnews_1067.madugong-analysis.md)
- [第 1066 期 · 老佛爷退出北京 布尔乔亚故事过时了](btnews/1001_1100/btnews_1066.madugong-analysis.md)

## 安装 Skill

想自己运行分析工具，先 clone 本仓库：

```bash
git clone https://github.com/liusining/mdg-media-skills.git
cd mdg-media-skills
```

再在仓库根目录安装 Skill：

```bash
npx --yes skills@latest add ./skills --all
```

这会从 `skills/` 安装本仓库提供的两个 Skill。

```
/madugong-content-analyzer 分析 1058 期
```

## 关键位置

- 节目文档位置：`btnews/`
- Skill 位置：`skills/`

## 节目文件命名约定

睡前消息每 100 期分一个目录，目录名为 `<起始期号>_<结束期号>`，期号 4 位前补 0：

```
btnews/<起始期号>_<结束期号>/btnews_<期号>.md
```

例：

- 第 1 期 → `btnews/0001_0100/btnews_0001.md`
- 第 1039 期 → `btnews/1001_1100/btnews_1039.md`

由 `madugong-content-analyzer` 生成的分析报告与原文件同目录，命名为 `btnews_<期号>.madugong-analysis.md`。
