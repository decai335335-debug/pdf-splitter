---
name: pdf-splitter
description: |
  将一个或多个 PDF 文件平均拆分为 N 等份，按指定命名规则保存到新文件夹。

  当用户说以下任何一种情况时，必须使用此 skill：
  - "分成两等分" / "分成N等分" / "平均拆分" / "等分" / "对半分"
  - "加后缀 _1/_2" / "拆成几份"
  - "同上"（紧跟之前的 PDF 拆分操作）
  - 提供了一个或多个 PDF 文件并要求拆分、切分、分割

  适用于：学习材料分册、题册按章节拆分、大型 PDF 分发、批量处理多个 PDF。
---

# PDF 拆分技能

## 核心逻辑

用 `py`（Windows Python）运行 pypdf，将每个 PDF 平均切成 N 份，保存到指定文件夹。

### 分份规则
- 总页数 ÷ N，余数分配给**前面**的份（前 `remainder` 份各多 1 页）
- 示例：13 页 ÷ 2 → 前 1 份 7 页、后 1 份 6 页
- 示例：74 页 ÷ 10 → 前 4 份各 8 页、后 6 份各 7 页

### 命名规则
- **后缀模式**（默认，N=2 最常用）：`原文件名_1.pdf`、`原文件名_2.pdf`
- **数字前缀模式**（用户明确要求时）：`01_原文件名.pdf`、`02_原文件名.pdf`

### 输出文件夹
- 用户指定路径时：用指定路径
- 未指定时：在原文件所在目录下创建 `split_output/` 子文件夹
- 多个 PDF 来自不同目录时：统一放到第一个文件所在目录的 `split_output/`

---

## 执行步骤

**第一步：确认参数**

从用户消息中提取：
1. PDF 文件路径列表（从 @ 引用或文字描述中获取）
2. 等分数 N（"两等分"→2，"5等分"→5，默认 2）
3. 输出文件夹（用户指定 or 自动确定）
4. 命名模式（后缀 or 前缀，根据用户描述判断）

**第二步：运行 Python 脚本**

用单次 `py -c "..."` 完成所有文件处理：

```python
import os
from pypdf import PdfReader, PdfWriter

files = [r"路径1", r"路径2"]   # 所有 PDF 路径
n = 2                          # 等分数
out_dir = r"输出文件夹路径"
prefix_mode = False            # True=数字前缀，False=数字后缀

os.makedirs(out_dir, exist_ok=True)

for fpath in files:
    reader = PdfReader(fpath)
    total = len(reader.pages)
    base_size = total // n
    remainder = total % n

    parts = []
    start = 0
    for i in range(n):
        size = base_size + (1 if i < remainder else 0)
        parts.append((start, start + size))
        start += size

    base = os.path.splitext(os.path.basename(fpath))[0]

    for i, (s, e) in enumerate(parts, 1):
        writer = PdfWriter()
        for j in range(s, e):
            writer.add_page(reader.pages[j])
        if prefix_mode:
            fname = f"{i:02d}_{base}.pdf"
        else:
            fname = f"{base}_{i}.pdf"
        out_path = os.path.join(out_dir, fname)
        with open(out_path, "wb") as f:
            writer.write(f)
        print(f"Written: {fname} (pages {s+1}-{e})")
```

**第三步：汇报结果**

用 Markdown 表格列出所有生成文件及页码范围，格式：

| 文件名 | 页码 |
|--------|------|
| `文件_1.pdf` | 第1-X页 |
| `文件_2.pdf` | 第X+1-Y页 |

若有多个源文件，按源文件分组展示。

---

## 注意事项

- Windows 环境使用 `py` 命令，不用 `python3`
- 中文路径直接传字符串，无需特殊处理
- 若 pypdf 未安装：`py -m pip install pypdf`
- 页数为 1 时无需拆分，提示用户
- 用户说"同上"时，沿用上一次操作的参数（N、文件夹、命名模式）
