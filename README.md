**English** | [中文](#chinese)

<a id="top"></a>

# nbody-gpu-sim

A CUDA N-body gravity simulation with real-time OpenGL rendering. It is a compact demo for comparing three force-computation methods on the GPU.

![Simulation and architecture UI](docs/screenshots/architecture-light.png)

## Run it

For the normal interactive build you need CUDA Toolkit 11.8+, a CUDA-capable NVIDIA GPU, CMake 3.18+, and OpenGL development libraries (GLFW, GLEW, GLM). If CUDA or the OpenGL dependencies are missing, `scripts/build.sh` can still build a reduced headless core, but not the visualizer.

```bash
git clone https://github.com/holtwood-projects/nbody-gpu-sim.git
cd nbody-gpu-sim
./scripts/build.sh
./build/nbody_sim 100000
```

Tests and benchmarks:

```bash
./scripts/test.sh
./scripts/benchmark.sh
```

## What it includes

- Direct N² force calculation as an exact reference
- Barnes-Hut tree approximation with roughly O(N log N) behavior
- Spatial Hash for short-range interactions
- Velocity Verlet integration for better long-term energy behavior
- CUDA/OpenGL interoperability, so particle positions can be rendered without copying them back to the CPU
- Non-interactive benchmarks and checkpoint import/export

Use `nbody_sim --help` for all options. A typical benchmark looks like:

```bash
nbody_sim --particles 100000 --method barnes-hut --benchmark --benchmark-output result.json
```

## Controls

| Key | Action |
| --- | --- |
| `Space` | pause or resume |
| `R` | reset the simulation |
| `1` / `2` / `3` | switch force algorithm |
| `C` | reset camera |
| mouse drag / wheel | rotate / zoom |
| `Esc` | quit |

## Documentation

- Online demo and documentation: <https://holtwood-projects.github.io/nbody-gpu-sim/>
- Detailed notes: [`docs/`](docs/)
- Examples: [`examples/`](examples/)

## License

[MIT](LICENSE)

---

<a id="chinese"></a>
[English](#top) | **中文**

# nbody-gpu-sim

一个用 CUDA 加速、OpenGL 实时渲染的 N 体引力模拟。项目规模不大，主要用来比较三种 GPU 上的受力计算方法。

![模拟与架构界面](docs/screenshots/architecture-light.png)

## 运行

正常交互构建需要 CUDA Toolkit 11.8+、支持 CUDA 的 NVIDIA GPU、CMake 3.18+，以及 OpenGL 开发库（GLFW、GLEW、GLM）。如果缺少 CUDA 或 OpenGL 依赖，`scripts/build.sh` 仍可构建精简的无界面核心库，但不会生成可视化程序。

```bash
git clone https://github.com/holtwood-projects/nbody-gpu-sim.git
cd nbody-gpu-sim
./scripts/build.sh
./build/nbody_sim 100000
```

测试和基准：

```bash
./scripts/test.sh
./scripts/benchmark.sh
```

## 包含内容

- Direct N² 精确受力计算，作为参考实现
- Barnes-Hut 树近似，复杂度约 O(N log N)
- 面向短程相互作用的 Spatial Hash
- Velocity Verlet 积分，长时间运行时能量表现更稳定
- CUDA/OpenGL 互操作，粒子位置不必复制回 CPU 就能渲染
- 非交互 benchmark 和 checkpoint 导入导出

完整参数见 `nbody_sim --help`。一次典型基准命令：

```bash
nbody_sim --particles 100000 --method barnes-hut --benchmark --benchmark-output result.json
```

## 操作

| 按键 | 作用 |
| --- | --- |
| `Space` | 暂停或继续 |
| `R` | 重置模拟 |
| `1` / `2` / `3` | 切换受力算法 |
| `C` | 重置相机 |
| 鼠标拖拽 / 滚轮 | 旋转 / 缩放 |
| `Esc` | 退出 |

## 文档

- 在线文档和演示：<https://holtwood-projects.github.io/nbody-gpu-sim/>
- 详细说明：[`docs/`](docs/)
- 示例：[`examples/`](examples/)

## 许可证

[MIT](LICENSE)
