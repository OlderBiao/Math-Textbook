# 高中数学自学教材 LaTeX 语法速查表

本速查表覆盖了编写高中数学教材 95% 以上所需的 LaTeX 语法。遇到不会写的符号，请优先使用文末推荐的辅助工具。

---

## 一、 文档结构与环境

### 1. 章节标题（自动编号，自动进目录）
```latex
\chapter{集合与常用逻辑用语}  % 章（仅 ctexbook 支持）
\section{集合的概念}          % 节（1.1）
\subsection{什么是集合？}     % 小节（1.1.1）

\textbf{这是加粗的重点文字}
\textit{这是斜体字}
% 换行：在行末加上两个反斜杠 \\ 即可强制换行，或在源代码中空一行（另起一段）。
% 行内公式：嵌在文字中间，用 $ 包裹
如果 \(x > 0\)，那么函数单调递增。

% 独立公式（无编号）：单独占一行并居中，用 \[ 和 \] 包裹
\[
    A \cap B = \{x \mid x \in A \text{ 且 } x \in B\}
\]

% 独立公式（带编号）：用 equation 环境
\begin{equation}
    f(x) = ax^2 + bx + c
\end{equation}

$x^2$            % 上标（平方）
$a_n$            % 下标（数列第n项）
$x_1, x_2$       % 多字符作下标，必须用花括号 {}
$\frac{a}{b}$    % 分数：a除以b
$\sqrt{x}$       % 根号x
$\sqrt[3]{x}$    % 三次根号x

\(\in\)             % 属于
\(\notin\)          % 不属于
\(\subset\)         % 真子集
\(\subseteq\)       % 子集
\(\cup\)            % 并集
\(\cap\)            % 交集
\(\emptyset\)       % 空集 (Ø)
\(\forall\)         % 任意 (倒A)
\(\exists\)        % 存在 (反E)
\(\Rightarrow\)     % 推出 (单向箭头)
\(\Leftrightarrow\) % 等价于 (双向箭头)
\(\neq\)            % 不等于
\(\geq\) , \(\leq\)  % 大于等于，小于等于

$\sin x, \cos x, \tan x$   % 三角函数（前面加反斜杠，字体才是正体）
$\log_2 x, \ln x$          % 对数
$\alpha, \beta, \theta, \pi$ % 希腊字母

% 大写空心字母（需 amssymb 宏包）：实数集、整数集、自然数集
\(\mathbb{R}, \mathbb{Z}, \mathbb{N}\)

\[
f(x) = 
\begin{cases}
    x^2, & x > 0 \\
    0, & x = 0 \\
    -x, & x < 0
\end{cases}
\]

% 1. 蓝色框：前置知识（提醒读者需要复习什么）
\begin{prereq}
你需要先掌握一元二次方程的解法。
\end{prereq}

% 2. 橙色框：思维碰撞（写易错点、思考过程）
\begin{thinking}
很多同学会在这里忘记考虑空集的情况，为什么？因为空集是任何集合的子集！
\end{thinking}

% 3. 绿色框：自我检验（章末或节末的提问）
\begin{selfcheck}
试着举出一个既是开区间又是闭区间的例子。
\end{selfcheck}

画图找符号（Detexify）
网址：http://detexify.kirelabs.org/
遇到不知道怎么敲的符号，直接用鼠标画出来，系统会告诉你代码怎么写。

可视化公式编辑器（LaTeX Live）
网址：https://www.latexlive.com/
遇到很长的复杂公式，像用 Word 一样点击生成，然后复制它的代码。

