# 合工大超越十套卷 · 数学一（2024 & 2025）

仅保留 **原题 YAML**、**TeX 源码** 与 **编译后的 4 页打印版 PDF**。

## 目录结构

```text
papers/
  2024/                   2024 年 10 套原题（1.yaml ~ 10.yaml + bundle.json）
  2025/                   2025 年 10 套原题（1.yaml ~ 10.yaml + bundle.json）
tex/
  npee-math-exam.cls      试卷 LaTeX 排版类
  LICENSE-CLASS.md        排版类许可证
  2024/                   2024 年 XeLaTeX 源码（main.tex + paper-001.tex ~ paper-010.tex）
  2025/                   2025 年 XeLaTeX 源码（main.tex + paper-001.tex ~ paper-010.tex）
pdf/
  2024年合工大超越十套卷·数学一（全10套·4页版）.pdf
  2025年合工大超越十套卷·数学一（全10套·4页版）.pdf
```

## 编译方式

本仓库使用 **XeLaTeX**（TeX Live 或 MiKTeX 均可，需安装 `ctex`、`xecjk`、`geometry`、`unicode-math`、`pgf`、`tasks`、`pdfpages`、`lm-math`）：

```powershell
cd tex/2024
xelatex -interaction=nonstopmode main.tex
xelatex -interaction=nonstopmode main.tex
```

`tex/2025` 同理。排版已关闭“考生注意事项”和考生信息栏，保留卷首标题，每套卷固定补足 **4 页** 以便双面打印。

## 勘误进度

- **2024 年**：已完成第一轮勘误与上下分式统一（卷一 ~ 卷十）。
- **2025 年**：待逐题勘误。
