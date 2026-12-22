[![Andrian-Maksym Balaichuk · Senior C++ Software Engineer · Bratislava, Slovakia](routing.svg)](https://andrian-maksym-balaichuk-dev.github.io/)

[**Try the route graph ↗**](https://andrian-maksym-balaichuk-dev.github.io/)　·　[Projects](#selected-projects)　·　[Benchmarks](#why-i-benchmark-build-configurations-separately)　·　[LinkedIn](https://www.linkedin.com/in/andrian-maksym-balaichuk/)

I work on **Sygic’s C++ routing engine and navigation SDK** at Eurowag. When I make graph search faster, I check which roads it selects. A shortcut for a car can put a truck on the wrong side of a low bridge.

I own lane guidance from architecture through regression testing and maintain the JNI bindings that connect Android apps to native C++.

## Selected projects

| Project | What to look for |
|---|---|
| [anpcx](https://github.com/andrian-maksym-balaichuk-dev/anpcx) | Skip redundant configuration in C++ builds with CMake, Ninja and Conan. |
| [WhyNot](https://github.com/andrian-maksym-balaichuk-dev/why_not) | Count the first failed check in a C++ hot loop, then inspect the rejection histogram. |
| [AsmStudio](https://github.com/andrian-maksym-balaichuk-dev/asm_studio) | Inspect control flow, apply compiler optimizations and simulate the result. |
| [function_wrapper](https://github.com/andrian-maksym-balaichuk-dev/function_wrapper) | Wrap overloaded C++17 callables with explicit ownership and multiple signatures. |
| [cpp-cmake-conan](https://github.com/andrian-maksym-balaichuk-dev/cpp-cmake-conan) | Start a C++23 library with separate app, test and benchmark targets. |
| [string_math](https://github.com/andrian-maksym-balaichuk-dev/string_math) | Evaluate expressions with typed variables and custom operators in C++23. |
| [cpp-skills](https://github.com/andrian-maksym-balaichuk-dev/cpp-skills) | Investigate memory usage, write regression tests and review C++ changes. |
| [Lumen](https://github.com/andrian-maksym-balaichuk-dev/lumen) | Explore a modular offline quiz app built with Kotlin, Compose and Room. |

## Why I benchmark build configurations separately

I measured no-op builds in **200 interleaved runs on an Apple M4** while developing anpcx. When recorded inputs match, the tool can go straight to Ninja.

| Configuration | Before | After |
|---|---:|---:|
| Project with `anpcx.toml` | 13.36 ms | **5.53 ms** |
| Plain CMake | 5.18 ms | 5.47 ms |

A single average would have hidden the small CMake regression. [See the benchmark methodology and results](https://github.com/andrian-maksym-balaichuk-dev/anpcx/blob/main/docs/performance/BENCHMARKS.md).
