# 4 × 4 Loopover NRG 的上帝数

[English](README.md)

**上帝数为 39。** 在 10,461,394,944,000 个可达局面中，有 **40** 个局面的距离达到最大值。本目录包含[论文](manuscript/paper.pdf)、[各距离的局面总数](distances.csv)、[最远局面及其解法](solutions.txt)、可独立运行的下界核验程序和枚举代码。

**核验进度。** 这是一项计算机辅助证明，部分内容已经 Lean 核验。Lean 从规则出发证明了一个距离恰为 39 的实例，并逐一核对了清单中的 2,862,546 个局面，确认每个局面都能在两步后离开清单。上界的形式化证明还依赖一个前提。清单必须包含所有无法用 36 步复原的可达偶色局面。要复现这部分外部计算，请[重新生成各层并比对完整的局面集合](#repeat-the-full-enumeration)。仅靠快速核验无法检验这个前提。

全程抓住 A 不换手。每步将 A 所在的行或列循环移动一格。目标是把全部十六个标记放回各自固定的初始位置。R、D、L、U 分别表示右、下、左、上。转半圈计两步。下面这个局面的距离恰好是 39。

```text
Start         Goal
L K J I       A B C D
H M F O       E F G H
B A C D       I J K L
P E N G       M N O P

RRDRRURRDDLURULULDRDLDLLULURDLLUULDLURU
```

[普通 4 × 4 玩法](https://www.speedsolving.com/threads/loopover-gods-number-upper-bounds-4%C3%974-asymptotics-etc.75180/post-1444389)允许换手。对于 NRG，早期公开工作已报告[一个需要 38 步的局面](https://www.speedsolving.com/threads/loopover-nrg-gods-number-upper-and-lower-bounds.84819/post-1444663)、[直至深度 28 的逐层计数](https://www.speedsolving.com/threads/loopover-nrg-gods-number-upper-and-lower-bounds.84819/post-1447219)和[一个 57 步的上界](https://www.speedsolving.com/threads/loopover-nrg-gods-number-upper-and-lower-bounds.84819/post-1536486)。我们的小规模搜索与大规模搜索彼此独立。复现这两项结果都无需对优先权作出主张。

## 快速开始

下载 [ZIP 压缩包](https://github.com/Myles-Math-Research/loopover-nrg-4x4/archive/refs/heads/main.zip)并解压，或克隆本仓库。在解压后的目录中使用 Python 3.11 或更高版本运行以下命令。快速核验无需用 pip 安装任何包。

```sh
python -B reproduce.py
```

这条命令核对各距离的总数，在实际棋盘上重建最后两次层间转移，回放全部 40 条解法，并比对轨道表。请预留约 1 GB 可用内存。在测试用笔记本电脑上，运行耗时 13 秒。如果系统中的 Python 3 可执行文件名为 `python3`，请改用该命令。

要重建每一层并比对完整的深度 36 清单，请使用配有 C++20 编译器、支持 OpenMP、SSE4.2、POPCNT 和 BMI2 的 x86-64 计算机。在 Windows 上安装 Visual Studio 2022 Build Tools，并选择“使用 C++ 的桌面开发”。在 Linux 上使用 GCC 11 或更高版本。把 `nrg-work` 换成 SSD 上的一个**全新**临时工作目录。SSD 至少要有 **320 GB 可用空间**，该工作目录的父目录必须已经存在。大规模搜索使用 28 个 OpenMP 线程。完整运行在主枚举结束后还会执行九次独立搜索。

```sh
python -B reproduce.py --full --scratch nrg-work
```

可用 `--smoke` 替换 `--full`，先完成初次构建并运行规模较小的 C++ 测试。该流程已在使用 Visual Studio 2022 的 Windows 和使用 GCC 11.4 的 Ubuntu 上核验。大规模计算在 Windows 上完成。[Lean 核验](#lean-scope)有单独的入口。

## 快速核验

使用 Python 3.11 或更高版本，启用断言，并从项目根目录运行。Python 核验脚本仅使用标准库。请在空间充足的磁盘上选用一个新的临时工作目录。以下命令在 Windows 的 Visual Studio 2022 x64 开发人员命令提示符中运行。

```bat
mkdir work
python -B verification/counts.py checkpoints records/sparse.log records/layers26.log records/layers29.log --output work/counts.csv
fc /b distances.csv work\counts.csv
python -B verification/tail.py checkpoints 38 --replay records/solve.log --solutions work/solutions.txt
fc /b solutions.txt work\solutions.txt
lean -j 1 verification/Proof.lean
```

第一项核验独立重建各块的轨道，验证索引布局和权重，并核对两种颜色各自的总数。第二项将保存的补集展开为实际棋盘局面，直接用行列移动检验相邻各层，并回放每个极值局面的解法。仓库未附早期和中期的位图。仅凭这些简短的核验无法证明大规模搜索遍历了所有必要的局面。

## 独立核验下界

C++ 构建使用 64 位小端序 x86、C++20、OpenMP、SSE4.2 CRC 和 POPCNT。共享头文件包含 BMI2 内建函数。测试用处理器支持 BMI2。`direct.cpp` 和 `meet39.cpp` 中的独立核验程序只需标准 C++。

```bat
call build.cmd work
work\direct.exe
work\meet39.exe 18
work\edge_audit.exe 4
work\bitmap_audit.exe src/layers.cpp
```

- `direct` 不做剪枝，沿四个方向全部展开，检验两个半径为 19 的普通球。每个球包含 49,821,823 个局面，两球不相交。连接两球的 186 条边对应 18,072 条最短移动序列。请预留约 2 GiB 内存。
- `meet39` 对独立生成的两份清单排序。一份对应不超过 18 的偶数长度，另一份对应不超过 19 的奇数长度。预期分别得到 14,747,807 和 35,074,016 个不同局面，匹配数为零。
- `edge_audit` 将每次块转移与实际棋盘上逐格移动的结果对照。在每条边上，程序分别测试所有蓝色排列和所有红色排列，包括省略的符号。
- `bitmap_audit` 在两种存储阈值的两侧，将完整规模的压缩并集与逐点求像的结果比较。参数是一个可读文件，用于初始化输入流。程序不从中读取搜索数据。

<a id="repeat-the-full-enumeration"></a>

## 复现完整枚举

请使用高速本地 SSD，开始时至少预留 320 GB 可用空间。主搜索交替使用两个工作文件，合计峰值约为 176 GB。深度 25 的续算文件占用 3.3 GB。代码在开始处理每个磁盘层之前都会检查是否有 120 GB 可用空间。测试用笔记本电脑配有 32 GB 内存。我们使用 Visual Studio 2022、Windows x64 和 28 个 OpenMP 线程。日志记录的三个主要阶段总共耗时约 30 分钟。运行时间取决于磁盘吞吐量和 CPU 性能。计算不使用 GPU。

以下命令只能在新的工作区中运行。逐层枚举程序会覆盖自身的奇、偶两个临时文件。切勿将它的工作路径指向仓库提供的检查点。第 26 层的输入应放在各层文件所在目录的父目录中。

```bat
mkdir work\sweep
work\sparse.exe 25 work/early25.bin > work/sparse.log
work\layers.exe work/sweep 26 28 > work/layers26.log
work\layers.exe work/sweep 29 47 > work/layers29.log
python -B verification/compare36.py work/sweep
python -B verification/counts.py work/sweep work/sparse.log work/layers26.log work/layers29.log --output work/rerun.csv
fc /b distances.csv work\rerun.csv
python -B verification/tail.py work/sweep 38 --reps work/rep.txt
work\solve.exe work/rep.txt 39 > work/solve.log
python -B verification/tail.py work/sweep 38 --replay work/solve.log --solutions work/replayed.txt
python -B verification/orbits.py solutions.txt records/farthest.reps records/nine.log --exe work/direct.exe --output work/orbits.csv
fc /b orbits.csv work\orbits.csv
```

停止参数 47 是安全上限。某一种颜色首次完全填满时，程序就会退出。预期在深度 38 时已有 5,230,697,472,000 个局面被标记，无一遗漏，而前一层还缺 40 个局面。最后一条调用 `direct` 的命令会重新执行九次独立的无剪枝搜索，可能比其他简短的核验更耗时。

`compare36.py` 分别独立解码存档和重新生成的深度 36 补集，再比对两组按绝对位置标记的棋盘局面是否完全相同。输出的 SHA-256 值是对排序后的局面计算的摘要。每个局面占 16 字节，A 用字节值零表示。文件偏移量可能随线程调度而变化。复现成功可以检验枚举的可重复性。使用同一套实现仍可能重现同一种系统性错误。独立的移动、分层和端点测试分别针对这一风险的不同环节。

完整索引以 `COMMIT` 结尾。续算时使用最新的完整索引和与之对应的工作文件，从下一深度开始，另取一个日志名。重新启动前，将任何不完整的索引另存到其他位置。旧索引若缺少配套的工作文件，就不能作为续算起点。从深度 26 开始，读取前一层的数据时会逐块检查 CRC。较早各层另有独立的计数核验，覆盖至距离 28。CRC 可发现意外的数据损坏，无法证明搜索正确。不同次运行的偏移量、耗时和解法顺序可能不同。

[orbits.csv](orbits.csv) 中的九个等价类由同时作用于格子和标记、并保持目标局面不变的对称变换确定。[solutions.txt](solutions.txt) 每行先按阅读顺序给出实际棋盘局面，再给出一种解法。[records/solve.log](records/solve.log) 中求解器的原始命中记录则给出*从已复原局面出发*的移动序列。独立核验程序将这些序列倒序，把各方向替换成相反方向，然后逐一检验每个局面。

<a id="lean-scope"></a>

## Lean 核验范围

使用 Lean 4.8.0，只需 Init。将 Lean 加入 PATH，选用一个全新的临时工作目录，从项目根目录运行以下命令。无需其他软件包。

```bat
python -B verify_lean.py work/lean
```

使用 `--lower-only` 可单独核验自足的下界证明。关于计算具体证明了什么，详见 [verification/Conclusion.lean](verification/Conclusion.lean)。

- [Proof.lean](verification/Proof.lean) 定义实际棋盘上的规则，核验这 39 步移动及最终局面，并证明关于奇偶性、中心化、对称性和覆盖性的引理。
- [Lower.lean](verification/Lower.lean) 和 [Enumeration.lean](verification/Enumeration.lean) 证明缩短后的搜索覆盖所有必要路径，紧凑表示下的转移与实际移动一致，且双向搜索未相遇就足以得出结论。只需保证相同局面的端点键值相同。键值碰撞只可能使这项分离检验无法通过。
- [Separation.lean](verification/Separation.lean) 在 Lean 内计算两次搜索的结果。[Lower39.lean](verification/Lower39.lean) 无需外部数据即可确立距离为 39 的见证局面和所需下界。计算使用 `native_decide`，经由 `Lean.ofReduceBool` 信任 Lean 的求值器。
- [make_tail.py](verification/make_tail.py) 根据保存的深度 36 补集，确定性地生成由中心化记录组成的 Lean 字符串。[Exit.lean](verification/Exit.lean) 证明两步走出清单就已足够。[ExitTest.lean](verification/ExitTest.lean) 在 Lean 中逐项核验。走出清单意味着到达清单以外的一条记录。
- [Conclusion.lean](verification/Conclusion.lean) 汇总以上结果。精确上界的证明**还需一个前提**。每个无法用 36 步走到目标的可达偶色局面，都必须出现在这份包含 2,862,546 条记录的清单中。这个前提和完整的距离分布依赖外部枚举。Lean 关于最大距离的结论是有条件的。极值集合的基数和表中的重数也来自外部计算。

## 论文与复用

[构建说明](manuscript/BUILD.md) 给出了固定版本的上游 JMLR 样式文件的网址和 SHA-256。构建前，把未经修改的样式文件放在 `paper.tex` 旁。论文使用预印本选项。这不表示已投稿或获得认可。

原创的 C++、Python、命令脚本和 Lean 文件按 [MIT 许可证](LICENSE) 提供。原创论文、文字、表格和新计算的数据按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 共享。请注明贡献者为 Loopover NRG 4x4 contributors，链接至来源和许可证，并标明所作修改。论文辅助脚本保留[自己的许可证](manuscript/STYLE-LICENSE)。第三方软件、论坛帖子和 JMLR 样式文件保留各自的声明与条款。历史距离计数作为回归核验的事实依据，出处如上，归于 Rokicki。算法、代码、核验和文字均在 OpenAI Codex 协助下完成。
