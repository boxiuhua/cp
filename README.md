# cp
彩票分析

## 运行

在项目根目录执行：

```bash
cd D:/workspase/rust/cp
cargo run --release
```

程序使用相对路径读取 `data/*.csv`，必须在项目根目录下运行才能加载真实历史数据。编译后的可执行文件位于 `target/release/lottery_stats.exe`，也可以直接运行。

启动网页分析页（默认端口 8081）：

```bash
cargo run --release -- serve 8081
```

其他子命令可用 `cargo run --release -- help` 查看。
