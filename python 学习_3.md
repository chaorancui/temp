[TOC]

# python 学习

## Python -m 介绍

`python -m <pkg>` 不是"执行某个文件"，而是让 Python 把包当脚本跑：解释器找到 harness 包后，执行包里的 `__main__.py`。所以入口是：

```python
# harness/__main__.py   ← 全部内容就 3 行
import sys
from .cli import main

raise SystemExit(main(sys.argv[1:]))
```

三件事各管一段：

| 代码                  | 作用                                                      |
| --------------------- | --------------------------------------------------------- |
| python3 -m harness    | 找到包 → 跑 **main**.py                                   |
| from .cli import main | 相对导入（. = 当前包），说明这是包内引用，不是普通脚本    |
| SystemExit(main(...)) | `SystemExit(0)` → 进程退出码 0；`SystemExit(2) → $?` 是 2 |

最后一行是整个退出码契约的实现：`main()` 返回 int，`raise SystemExit(int)` 把它变成 shell 的 `$?`。所以 `ci/run.sh` 能直接靠 `$?` 判断"用例失败(1)"还是"环境错误(2)"。

**sys.argv[1:] 为什么从 1 开始**
`-m` 模式下 `sys.argv[0]` 是 `__main__.py` 的绝对路径，用户参数从 [1:] 开始。这就是为什么前面要切掉第一个。

**子命令怎么分发**
`cli.py` 里是经典的 **subparser + 回调** 模式：

```python
sub = parser.add_subparsers(dest="command", required=True)

p = sub.add_parser("build", help="convert irpb to omc")
p.add_argument("cases", nargs="*")
p.set_defaults(func=cmd_build)      # ← 绑函数
...
def main(argv=None):
    args = build_parser().parse_args(argv)
    return args.func(args)          # ← 按命令调对应函数
```

`set_defaults(func=...)` 把函数塞进 Namespace，最后一行统一调用。
新增子命令 = 加 3 行，`main()` 一个字不用改。`required=True` 保证不带子命令时直接报错，不会静默什么都不做。

**目录自适配的两层机制**

第一层：Python 侧 —— 靠 **file**，不靠 cwd

```python
# harness/config.py:10
ROOT = Path(__file__).resolve().parent.parent   # harness/config.py → harness/ → 项目根
CASES_DIR = ROOT / "cases"
BUILD_DIR = ROOT / "build"
```

`__file__` 是模块自身的绝对路径，所以项目根是算出来的，不是你 `cd` 出来的。你在 `/tmp` 里 `import harness` 也照样能找到 `cases/`。
但有个前提：`-m` 会把当前工作目录塞进 `sys.path[0]`（这是 `python -m` 特有的行为，`python xxx.py` 塞的是脚本所在目录）。所以必须在项目根执行，否则连 `import harness` 都失败 —— 这就是 `ci/run.sh` 开头先 `cd "$PROJECT_ROOT"` 的原因。

第二层：用例发现 —— 靠 glob，零注册

```python
# harness/model.py:70
for case_yaml in sorted(root.glob("*/*/case.yaml")):
    case = Case(op_type=case_path.parent.name, slug=case_path.name, ...)
```

`*/*/case.yaml` 固定两层：`cases/<OpType>/<slug>/case.yaml`。op_type 和 slug 直接从目录名取，没有清单文件、没有注册表。所以：

- 新算子落盘 = 自动被发现，不用改任何代码
- 删掉目录 = 自动消失
- cases/ 不存在 → 返回空列表，不抛异常

选择器匹配三种粒度（model.py:\_matches）：
selector in (case.case_id, case.slug, case.op_type, f"{op_type}/{slug}")
所以 `gen-script rope`、`gen-script <slug>`、`gen-script rope/<slug>` 都能命中，`gen-script` 不带参数 = 全部。
