# llama.cpp Vulkan (aarch64) CI build

只用来在 GitHub 的 arm64 runner 上编译 llama-server（Vulkan 后端），产物走 Actions artifact。
本机是 Android proot，waitpid 模拟不完整，无法本地编译大规模 C++ 工程。
