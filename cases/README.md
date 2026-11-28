# cases（用户案例目录）

这里放你自己的案例。最省事的做法：复制示例目录。

Windows：

```powershell
Copy-Item -Recurse examples\case4 cases\<case-id>
```

macOS / Linux：

```bash
cp -r examples/case4 cases/<case-id>
```

然后按 `docs/SOP-谋划流程-v0.1.md` 修改：

```
background.txt
goal.json
sir.json
game_input.json
payoffs.json
plans.json
tree_spec.json
decision.json
```

运行：

```bash
python tools/run_pipeline.py --case cases/<case-id> --out <输出目录>
python tools/render_report.py --case cases/<case-id> --out cases/<case-id>/report.html
```
