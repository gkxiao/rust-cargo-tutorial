# rust-cargo-tutorial

## 安装编译器

使用普通用户、清华源安装rust。
先设置环境变量，让 rustup 走清华镜像源，再执行安装脚本：

```bash
export RUSTUP_DIST_SERVER="https://mirrors.tuna.tsinghua.edu.cn/rustup"
export RUSTUP_UPDATE_ROOT="https://mirrors.tuna.tsinghua.edu.cn/rustup/rustup"
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
运行后会出现交互选项：
```
1) Proceed with installation (default)
2) Customize installation
3) Cancel installation
```
直接回车选 1 即可。

## 安装后处理

安装脚本结束后，提示你 source 环境变量：

```bash
source ~/.cargo/env
```

之后再验证：

```bash
rustc --version
cargo --version
```

现在可以开始使用cargo编译软件了。

## 编译

```bash
cargo build --release
```

第一次编译需要拉取代码，可能比较慢。如果有多台机器需要安装，比较好的方法是下载离线依赖文件，准备一个离线安装包。

## 下载离线依赖文件

Rust 支持**离线打包源码 + 所有依赖**，拷贝到断网机器直接编译，不需要访问 crates.io。

### 1. 在项目根目录执行 
```bash
# 下载全部依赖到 ./vendor
cargo vendor vendor
```

执行完成后，会输出一段配置，类似：

```bash
To use vendored sources, add this to your .cargo/config.toml for this project:
[source.crates-io]
replace-with = "vendored-sources"
[source.vendored-sources]
directory = "vendor"
```

### 2. 在项目目录新建 / 修改 `.cargo/config.toml`，粘贴上面这段内容：
```bash
mkdir -p .cargo
cat > .cargo/config.toml <<'EOF'
[source.crates-io]
replace-with = "vendored-sources"
[source.vendored-sources]
directory = "vendor"
EOF
```

### 3. **打包整个项目目录**（源码 + Cargo.toml/Cargo.lock + vendor + .cargo 配置）

```bash
tar -zcvf rdkit-3dqsar_offline.tar.gz rdkit-3dqsar/
```
重点：`Cargo.lock` 必须一起打包！它锁定依赖版本，离线编译必须依赖它。

### 4. 把 `rdkit-3dqsar_offline.tar.gz` 传到**无法上网的目标机器**，解压后直接编译：

```bash
tar -zxvf rdkit-3dqsar_offline.tar.gz
cd rdkit-3dqsar
# 这里不会联网拉取任何包
cargo build --release
```
断网机器上**仍然需要提前装好 rust 工具链（rustup + cargo/rustc）**，版本建议 ≥1.78，和你打包机器尽量一致。
