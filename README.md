# Code Brief Logic and Basic Function Explainer

一个用于简要说明代码流程、解释函数通用用法的 Codex Skill，默认使用中文输出，适合代码学习、课堂笔记和实验报告整理。

## 功能

- **代码逻辑**：按执行顺序用自然语言概述实现步骤，不夹杂具体函数名或代码细节。
- **涉及函数与功能**：列出实际涉及的主要函数，以“函数名（通用参数说明）：功能”的方式解释。
- **只读分析**：重新读取指定文件，不修改、不运行代码，也不安装程序依赖。
- **多文件支持**：分别说明每个文件，尤其适合 Python 实验程序。

## 安装

下载本仓库，将包含 `SKILL.md` 和 `agents/` 的文件夹命名为 `code-brief-logic-and-basic-function-explainer`，放入个人技能目录：

```text
~/.codex/skills/code-brief-logic-and-basic-function-explainer/
├── SKILL.md
└── agents/
    └── openai.yaml
```

Windows 默认目录为 `%USERPROFILE%\.codex\skills\`。如果设置了 `CODEX_HOME`，则使用该目录下的 `skills/`。本技能仅包含说明文件，不需要安装额外的 Python 包。

## 使用

在 Codex 中输入技能名称和待分析的文件路径：

```text
使用 $code-brief-logic-and-basic-function-explainer 读取“你的代码文件路径”，
分别输出代码逻辑和涉及函数与功能，不修改文件。
```

也可以一次指定多个文件，或在请求中进一步调整说明的详略。

## 使用效果展示

以下是展示输出风格的简短示例，具体输出会根据实际代码调整。

输入代码 `image_preview.py`：

```python
import cv2
import matplotlib.pyplot as plt

image = cv2.imread("sample.png")
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
small = cv2.resize(gray, (28, 28))
plt.imshow(small, cmap="gray")
plt.show()
```

输出示例：

**一、image_preview.py（图片预览程序）**

**代码逻辑：**

1）读取待处理图片。

2）将图片转换为灰度图。

3）调整图片尺寸。

4）显示处理后的图片。

**涉及函数与功能：**

cv2.imread(图片路径)：读取图片。

cv2.cvtColor(图像, 颜色转换方式)：转换图像的颜色空间。

cv2.resize(图像, (宽度, 高度))：调整图像尺寸。

plt.imshow(图像数据, cmap=颜色映射)：显示图像，可选择灰度等颜色映射。

plt.show()：无需填写参数，展示绘图窗口。

## 文件说明

- `SKILL.md`：技能触发条件、分析规则和输出格式。
- `agents/openai.yaml`：技能显示名称、简介和默认调用提示。
- `README.md`：安装方式、使用方法和效果示例。

本技能生成的是代码说明，不代替运行测试；空文件、仅含注释的文件或缺失文件会如实说明。

本skill是本人发布的第一个内容，若有问题瑕疵可以联系我修改，感谢。
