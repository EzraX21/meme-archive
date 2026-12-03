# 演示 GIF 是怎么做的

GIF 里是**真机输出**：asciinema 录终端，agg 转 GIF，等宽字体用
[Maple Mono NF CN](https://github.com/subframe7536/maple-font)。

```bash
# 0) 下载字体（MapleMono-NF-CN.zip），解压到 ./fonts
# 1) 录一遍 README 里那 4 条命令（不需要安装，python3 -m memearchive 直接跑）
asciinema rec --cols 100 --rows 32 -c "bash demo.sh" demo.cast

# 2) 转 GIF
agg --font-dir fonts \
    --text-font-family "Maple Mono NF CN" \
    --emoji-font-family "Noto Color Emoji" \
    --fps-cap 12 --speed 1.15 \
    demo.cast docs/demo.gif
```

要点：

- 100 列够用：`stats` 的分类柱状图最宽约 90 列。
- `--fps-cap 12` 把 GIF 压在 150 KB 以内（pre-commit 上限 500 KB）。
- 演示只演成功路径。
