# 合工大超越十套卷 · 数学一（2024 & 2025 勘误版）

本仓库为 **2024、2025 年合工大超越十套卷（数学一）的勘误版本**，直接下载根目录 PDF 即可打印使用（每套固定 4 页，已去除考生注意事项与考生信息栏）。

## 文件说明

- `2024年合工大超越十套卷·数学一（全10套·4页版）.pdf`（已勘误）
- `2025年合工大超越十套卷·数学一（全10套·4页版）.pdf`（已勘误）
- `papers/`：2024、2025 年原题 YAML
- `tex/`：对应的 XeLaTeX 源码与排版类 `npee-math-exam.cls`

## 重新编译

```powershell
cd tex/2024   # 或 tex/2025
xelatex -interaction=nonstopmode main.tex
xelatex -interaction=nonstopmode main.tex
```
