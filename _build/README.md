# _build — 站点生成器

读 `data/*.json` 渲染 7 个静态页面到 `dist/`。只做渲染，不含任何内容硬编码——条目增删改只动 `data/`，不动这里。

| 脚本/文件 | 用途 | 输入 → 输出 |
|---|---|---|
| `build.py`（canonical，唯一构建入口） | 渲染全站页面：首页 / 情报流 / 案例库 / 工具库 / 打法图谱 / 收入洞察 / 方法 | `data/*.json` + `template.css` → `dist/*.html` |
| `template.css` | 全站样式，由 `build.py` 内联进每个页面 | — |

运行（仓库根目录）：

```bash
python3 _build/build.py
```

Python 3.11+，仅标准库（json/os/shutil/html），无第三方依赖。CI 中由 `deploy.yml` 在 push 到 main 时自动运行。