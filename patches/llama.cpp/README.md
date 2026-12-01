# llama.cpp patches

Ollama applies every `*.patch` in this directory to the pinned llama.cpp through its
`llama/compat` mechanism.

`900-sycl-aot-4gb-buffers.patch` was removed after Ollama v0.40.18 pinned llama.cpp
`b12651`, which already contains the upstream fix
([ggml-org/llama.cpp#31873](https://github.com/ggml-org/llama.cpp/pull/31873),
`dcbff21`). Builds pinned to Ollama v0.40.17 or older still need it for AOT images;
take the patch from git history.
