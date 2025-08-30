# ffmpeg7.1-rk3588-lab
一个专注于在 Rockchip RK3588 开发板上学习和实践 FFmpeg 7.1 的项目仓库。本项目详细记录了从环境搭建、依赖库交叉编译到FFmpeg本身在ARM64平台上的编译与使用的全过程。

## 📖 内容涵盖

*   **环境搭建**: 用于RK3588的交叉编译工具链配置。
*   **依赖库编译**: 逐步指导如何为ARM64架构交叉编译x264、x265、OpenSSL等FFmpeg常用依赖库。
*   **FFmpeg编译**: 针对RK3588平台的FFmpeg 7.1 定制化编译与配置。
*   **示例与测试**: 提供的编译好的二进制文件、测试脚本以及使用例程。
*   **问题与解决方案**: 记录在编译和使用过程中遇到的典型问题及其解决方法。

## 🛠️ 快速开始

### 前提条件
1.  Ubuntu 开发环境
2.  正点原子/其他品牌的 RK3588 开发板
3.  对应的交叉编译工具链 (如 `aarch64-linux-gnu-`)

### 克隆仓库及源码
```bash
git clone --recursive https://github.com/你的用户名/ffmpeg-rk3588-lab.git
cd ffmpeg-rk3588-lab

ffmpeg-rk3588-lab/
├── README.md                   # 项目说明（本文档）
├── LICENSE                     # 开源许可证（建议使用MIT）
├── build_scripts/              # 自动化编译脚本
│   ├── build_x264.sh
│   ├── build_openssl.sh
│   └── build_ffmpeg.sh
├── third-party_libraries/      # 第三方库源码（作为子模块）
│   ├── x264
│   ├── 
│   └── openssl
│   └──
├── ffmpeg-sources/             # FFmpeg 源码（作为子模块）
│   └── ffmpeg-7.1
├── configs/                    # 各种配置文件和补丁
└── output/                     # 编译输出目录（可选，可在.gitignore中忽略）
    ├── bin/
    ├── include/
    └── lib/
