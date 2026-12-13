# llama-cpp-colab-t4

Automated GitHub Actions build of [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) (`b13171`) with native CUDA `SASS` kernels compiled specifically for Google Colab NVIDIA Tesla T4:

- `sm_75` (`75-real`) — NVIDIA Tesla T4 (eliminates 3–5 minute PTX JIT compilation on every fresh Colab T4 VM)
- FlashAttention quants `q4_0-q4_0;f16-f16` (fast build & exact match for T4 Q4_0 KV cache)
- Built with `GGML_BACKEND_DL=ON` (`llama-server`, `libggml-cuda.so`, `libggml-cpu.so`)

Licensed under MIT (upstream `llama.cpp` LICENSE included in release tarball).
