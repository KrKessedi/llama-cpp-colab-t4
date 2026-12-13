# llama-cpp-colab-t4

Automated GitHub Actions build of [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) (`b13171`) with native CUDA `SASS` kernels compiled specifically for Google Colab GPUs:

- `sm_75` (`75-real`) — NVIDIA Tesla T4 (eliminates 3–5 minute PTX JIT compilation on every fresh Colab T4 VM)
- `sm_80` (`80-real`) — NVIDIA A100
- `sm_89` (`89-real`) — NVIDIA L4

Licensed under MIT (upstream `llama.cpp` LICENSE included in release tarball).
