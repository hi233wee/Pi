# Pi

用 Chudnovsky 公式 + 二进制分裂（binary splitting）计算圆周率 π 的控制台程序，位数由 `PI.cpp` 中的 `Precision` 宏控制（当前为 100000 位，编译期常量）。

## 功能

- 运行后输出 π 的十进制数字。
- 打印所用精度与计算耗时（毫秒，Windows 高精度计时器）。
- 使用 UTF-8 控制台代码页（`SetConsoleOutputCP(65001)`），保证中文输出不乱码。

## 文件

| 文件 | 内容 |
|---|---|
| `PI.cpp` | 程序入口：设置控制台编码、计时并调用 `get_PI<Precision>()` 输出结果 |
| `PI.hpp` | `Chudnovsky<Precision>()`：按 Chudnovsky 公式（`sqrt(10005)`、`426880`、`binary_splitting`）求 π；`get_PI<Precision>()` 为对外入口 |
| `BigNum.hpp` | 高精度大数 `BigNum<Precision>`：定点存储、四则运算、`ostream <<` 输出、`binary_splitting` 等 |
| `Newton.hpp` | 用牛顿迭代 `x ← x(2 − b·x)` 求倒数 `1/x` |
| `isqrt.hpp` | 牛顿迭代求整数平方根 |
| `log2.hpp` | 计算 `ui64` 的二进制位长 |
| `NTT.hpp` | NTT 相关模数定义（为高精度乘法预留） |
| `type.hpp` | 基础类型别名（`i8`…`ui128` 等） |

## 编译运行

- 需要 C++20 与 Windows 环境（`PI.cpp` 使用了 `windows.h` 计时与控制台 API）。
- 在项目根目录执行：

```bash
g++ -std=c++20 -O2 PI.cpp -o PI.exe
./PI.exe
```

- 修改位数只需改 `PI.cpp` 里的 `#define Precision ...`（必须是编译期常量，代码注释建议不超过 5e6）。位数越大，耗时和内存占用越高。
