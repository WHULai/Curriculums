# 机器人学 II 期末模拟卷

从上一级目录打开试卷和图解答案两份 PDF。题号连续，图解答案首页的题号可点击。100 分与 120 分钟是练习安排，题目按课堂内容自行编制。

## 编译

保留本目录与课程 `img` 目录的相对位置。在本目录下使用已安装 XeLaTeX、Fandol 字体与 latexmk 的 TeX 发行版运行下列命令。

```sh
latexmk -xelatex -interaction=nonstopmode -halt-on-error paper.tex
latexmk -xelatex -interaction=nonstopmode -halt-on-error answers.tex
```

生成的 `paper.pdf` 是试卷，`answers.pdf` 是答案。两份文件使用同一个 `questions.tex` 中的题干和 `design.tex` 中的版式。填空、单选、简答和计算解答分别见 `fill.tex`、`choice.tex`、`short.tex` 与 `calc25.tex` 至 `calc28.tex`。改数字后需要同步核对答案首页和各题的演算。

## 出处

题解按章标明课件页码。第 2 章使用幻灯片序号，第 3 至 5 章使用课件 PDF 页序。第 23 题依据老师点名的视觉伺服和控制作业第 5 题，框图取自教材第 15.5 节。课件图片索引见[原图出处](../../img/lecture/README.md)。题中的波形、坐标、数值和图像模板算例用于纸笔练习。
