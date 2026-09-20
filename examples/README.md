# 独立排版示例

本目录提供三份完整的 ClarityCV 示例。根目录 `claritycv.tex` 直接使用 `claritycv.cls` 的默认风格；本目录示例继承这套默认值，只通过 `\resumesetup` 覆盖各自与默认风格不同的主题参数：

| 示例 | 条目样式 | 主题差异 |
| --- | --- | --- |
| `classic-clean.tex` | 普通条目、渐变细线 | 墨蓝主题与砖红强调；`8.6pt` 紧凑正文 |
| `modern-colorblocks.tex` | Logo 公司色块、较粗章节线 | 深青主题；蓝色与粉色 Logo 分别匹配同色系色块；`8.8pt` 正文 |
| `minimal-mono.tex` | 普通条目、极细章节线 | 黑灰单色主题 |

每个 `.tex` 都包含完整导言区、头部和正文，不依赖 `\input`、共享正文或 `\Example...` 包装命令。三个示例与根目录 `claritycv.tex` 使用同一套虚构文案及 `images/placeholder-id-photo-transparent.png` 虚构照片，文档类不会裁切图片透明区域。

示例正文同时展示：

```tex
\begin{itemize}
  \item 无编号列举
\end{itemize}

\begin{enumerate}
  \item 有编号列举
\end{enumerate}
```

从项目根目录单独编译任意示例：

```bash
latexmk -xelatex -output-directory=examples examples/classic-clean.tex
latexmk -xelatex -output-directory=examples examples/modern-colorblocks.tex
latexmk -xelatex -output-directory=examples examples/minimal-mono.tex
```


## 项目标签与点击跳转

四份示例均在项目经历标题中使用 `\projectbadge{项目一}` / `\projectbadge{项目二}`，并演示从工作经历的“设备异常预警系统”跳到对应项目详情。其他工作条目没有对应详情，不添加链接。

~~~tex
% 工作经历：
\textbf{\hyperlink{proj-monitoring}{\textcolor{black}{设备异常预警系统}}：}
% 项目经历标题参数：
{\hypertarget{proj-monitoring}{\projectbadge{项目二}设备异常监测与预警系统}}
~~~

标签接收完整文字；默认背景为 ResumePrimary、文字为 white，随示例主题变化。同一份示例中的项目标签统一使用默认主题色。全局设置采用 project-badge- 前缀，可配置颜色、字号、字重、圆角、内边距及后间距；局部设置仅影响当前标签。

完整参数表和内部跳转规则见 [中文文档](../README.zh-CN.md#项目标签与内部跳转) / [English documentation](../README.md#project-badges-and-internal-links)。hyperlink 和 hypertarget 来自已加载的 hyperref，无需额外定义命令。
