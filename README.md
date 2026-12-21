# Bevy Flash

[![MIT/Apache 2.0](https://img.shields.io/badge/license-MIT%2FApache-blue.svg)](https://github.com/aojiaoxiaolinlin/bevy_flash/#license)
[![Crates.io](https://img.shields.io/crates/v/bevy_flash.svg)](https://crates.io/crates/bevy_flash)
[![Downloads](https://img.shields.io/crates/d/bevy_flash.svg)](https://crates.io/crates/bevy_flash)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/aojiaoxiaolinlin/bevy_flash)
[![Discord](https://img.shields.io/discord/1420207300710236180.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://discord.gg/aDzUKVE4)

Play baked Flash animations and vector UI in Bevy.


面向 Bevy 的 Flash 矢量动画和 UI 库。SWF 由 [vatf](https://github.com/aojiaoxiaolinlin/vatf) 提前编译为 VAB；运行时加载烘焙帧，不解释 ActionScript，也不计算普通 Sprite 时间轴。

当前库版本为 0.4.0，配套 Bevy 0.20 和 vatf 0.2。VAB 格式版本为 2，与库版本独立；读取端要求格式版本精确匹配，不兼容的布局变更需要提高格式版本并重新转换资源（0.4.0 不再兼容 v1 产物，需使用 vatf 0.2 重新转换）。API 仍可能随 0.x 版本演进。
它提供视觉动画资源播放，不执行 ActionScript 或 Flash 游戏逻辑。

## 安装

在宿主项目的 `Cargo.toml` 中添加：

```toml
[dependencies]
bevy = { version = "0.20", default-features = false, features = ["2d", "ui_bevy_render"] }
bevy_flash = "0.4.0"
```

需要支持 edition 2024 及 Bevy 0.20 要求的 stable Rust 工具链。默认启用 `ui`；只使用世界动画时可设置 `bevy_flash = { version = "0.4.0", default-features = false }`。SWF 转换需要另外安装 `vatf`，插件本身不提供命令行程序。WASM 构建与浏览器渲染未包含在当前 CI 验证范围内。

## 渲染展示

以下是已有 GPU 测试直接渲染与读回的图片，保留透明背景，不是 JPEXS 导出的 PNG。
静态截图展示某一帧。

### 角色动画、位图与滤镜

![spirit2159src 动画帧](https://raw.githubusercontent.com/aojiaoxiaolinlin/bevy_flash/HEAD/docs/images/spirit2159src.png)

`spirit2159src` 的单帧输出；无滤镜且不重叠的固定功能混合走直绘快路径，顶层 Camera2d 的 Lighten 使用 Max 近似（嵌套与离屏目标内使用精确混合）。

### 静态与动态矢量 UI

![名字框：可编辑文字交给 Bevy UI](https://raw.githubusercontent.com/aojiaoxiaolinlin/bevy_flash/HEAD/docs/images/nameplate.png)

名字框由矢量资源绘制，SWF 的可编辑文字被移除，玩家名字由宿主 Bevy UI 提供。

![sparkles 动态背景的一个渲染帧](https://raw.githubusercontent.com/aojiaoxiaolinlin/bevy_flash/HEAD/docs/images/animated-background.png)

`background551284.swf#sparkles` 的一个动画帧，子时间轴已离线展开。

### 原生按钮状态

| 普通 up | 悬停 over | 按下 down |
|---|---|---|
| ![up](https://raw.githubusercontent.com/aojiaoxiaolinlin/bevy_flash/HEAD/docs/images/button-up.png) | ![over](https://raw.githubusercontent.com/aojiaoxiaolinlin/bevy_flash/HEAD/docs/images/button-over.png) | ![down](https://raw.githubusercontent.com/aojiaoxiaolinlin/bevy_flash/HEAD/docs/images/button-down.png) |

SWF 的 hit 是命中几何，不是点击或焦点外观。截图来源与重新生成方法见 [图片说明](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/docs/images/README.md)。

## 已实现功能

| 功能 | 当前实现 |
|---|---|
| 图形 | 实色、渐变（256×N 共享图集）、位图、烘焙 Morph 网格、嵌套 alpha 遮罩；紧凑顶点与自动 `u16` 索引 |
| 滤镜 | Blur、Glow、ColorMatrix、DropShadow、Bevel、Convolution、GradientGlow、GradientBevel；支持 `VabFilterQuality` 可选模糊降采样 |
| 混合 | Normal、Layer、Add、Subtract、Screen；顶层 Camera2d 的 Lighten 为 Max 近似；离屏/UI 及嵌套隔离层支持全部 9 种复杂目标采样混合（Multiply、精确 Lighten、Darken、Difference、Invert、Alpha、Erase、Overlay、HardLight）；无滤镜且无自重叠的固定功能混合组自动走直绘快路径 |
| 动画控制 | 根标签动作、帧事件、循环/单次、动作队列、fallback、终止播放锁定、暂停/速度/定位 |
| 换肤与文本 | 具名皮肤；普通动画的静态 DefineText/DefineText2 烘焙为字形图形 |
| 矢量 UI | ExportAssets 子资产、静态/动态 UI、原生按钮、比例布局与按依赖细粒度失效的栅格缓存 |
| 导入 | vatf CLI（VAB v2 按块无损压缩）、可选 Bevy SWF→VAB 预处理、前置可达性与引用裁剪、热重载 |
| 资源复用 | 帧内中间纹理复用、尺寸分级、驻留预算、滤镜元件印章缓存与相邻合批、自动 `Aabb` 视锥裁剪、容量增长式 GPU 缓冲与可选诊断 |

## 使用与示例

宿主加入 `FlashPlayerPlugin`，加载 `.vab`，由 `VabPlayer` 控制根动画。每个可见动画作为一个整体进入 Camera2d 的 `Transparent2d` 排序。相机上的 `Msaa` 控制世界动画抗锯齿；`CompositingSpace::Srgb` 用于 Flash 风格的颜色合成。

### 世界动画最小用法

把已转换的文件放入宿主 `assets/` 目录：

```rust
use bevy::prelude::*;
use bevy_flash::{
    FlashPlayerPlugin,
    vab_asset::VabAssetHandle,
    vab_player::VabPlayer,
};

fn main() {
    App::new()
        .add_plugins((DefaultPlugins, FlashPlayerPlugin))
        .add_systems(Startup, setup)
        .run();
}

fn setup(mut commands: Commands, assets: Res<AssetServer>) {
    commands.spawn((Camera2d, CompositingSpace::Srgb, Msaa::Sample4));
    commands.spawn((
        VabAssetHandle(assets.load("spirit2159src.vab")),
        VabPlayer::default(),
        Transform::default(),
    ));
}
```

默认播放器循环首个动作，等待资产加载后开始推进。实体与相机的 `Transform` 由宿主设置；
插件不按每帧 bounds 自动居中。Flash 的 Y 向下在世界显示时转换为 Y 向上。
不同素材的注册点可能不同，预览定位可参考 `show_demo` 和 [坐标文档](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/docs/coordinates-and-origin.md)。

取得已加载的 `VabAsset` 后可以控制播放和换肤：

```rust,ignore
// 名称仅作示例，须使用资源实际的动作、槽和变体名。
player.set_fallback_loop(asset, "idle")?;
player.play_once(asset, "attack")?; // 播完自动回到 idle
player.play_once(asset, "skill_start")?
    .then_once(asset, "skill_end")?
    .then_loop(asset, "idle")?;
player.play_terminal(asset, "death")?; // 播完保持末帧并锁定，不回到 idle
// 复活时显式解除锁定：player.reset_terminal();
skin.set(asset, "hand", "red_armor")?;
```

fallback 需要显式指定。通过 `MessageReader<VabFrameEvent>` / `MessageReader<VabCompleteEvent>`
消费事件；动画链不需要宿主监听完成事件来手动跳转。完整 API 见 [播放文档](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/docs/playback-api.md)。

### 矢量 UI 最小用法

矢量 UI 另加 `VabUiPlugin`：

```rust
use bevy::prelude::*;
use bevy_flash::{FlashPlayerPlugin, vab_ui::{VabButtonNode, VabImageNode, VabUiPlugin}};

fn setup(mut commands: Commands, assets: Res<AssetServer>) {
    commands.spawn(Camera2d);
    commands.spawn((
        VabImageNode::new(assets.load("nameplate3.vab#name_kuang")),
        Node { width: px(240), ..default() },
    ));
    commands.spawn((
        VabButtonNode::new(assets.load("login.vab#login_button")),
        Node { width: px(180), ..default() },
    ));
}

fn main() {
    App::new()
        .add_plugins((DefaultPlugins, FlashPlayerPlugin, VabUiPlugin))
        .add_systems(Startup, setup)
        .run();
}
```

UI 导出名来自 SWF 的 `ExportAssets`。只指定宽度时，高度按资源比例测量；静态 UI、动态 UI 和按钮都复用同一个矢量渲染器及尺寸缓存。新图片绘制完成前保留上一张画面。按钮由 Bevy `Hovered` / `Pressed` 选择 `up/over/down`，业务逻辑通过 `ui_widgets::Activate` 事件由宿主处理。

同时指定宽高时默认 Contain 保持比例；需要变形时才使用 `VabImageFit::Stretch`。
动态导出同样使用 `VabImageNode`，通过 `VabUiPlayback` 控制暂停和速度。
也可用类型化标签，如 `VabAssetLabel::Graphic("sparkles").from_asset("background.vab")`。

### 可运行示例

先克隆仓库并进入目录：

```sh
git clone https://github.com/aojiaoxiaolinlin/bevy_flash.git
cd bevy_flash
```

以下命令在完整仓库中执行；crates.io 发布包不包含示例、测试和美术素材。效果取决于示例当前选择的素材和动作名。

| 示例命令 | 内容 |
|---|---|
| `cargo run --example spirit` | 简洁的世界动画播放 |
| `cargo run --example show_demo` | 动作切换、播放队列和 fallback |
| `cargo run --example wu_kong_skin` | 具名换肤 |
| `cargo run --example spirit_diagnostics` | CPU/GPU、缓存和纹理池诊断 |
| `cargo run --example ui_graphics` | 静态矢量 UI、尺寸与比例适配 |
| `cargo run --example animated_ui` | 含子动画的矢量 UI |
| `cargo run --example ui_buttons` | 原生 SWF 按钮；空格切换禁用 |
| `cargo run --features asset_processor --example processed_ui` | 直接加载 SWF，由 Bevy 编译、缓存和加载 UI 子资产 |

## SWF → VAB 导入

安装转换器后执行三种转换之一：

```sh
cargo install vatf --version 0.2.0 --locked

vatf "path/to/character.swf" -o "path/to/character.vab"
vatf "path/to/ui.swf" --ui -o "path/to/ui.vab"
vatf "path/to/background.swf" --ui-animated -o "path/to/background.vab"
```

- **动画**：根 MC 已是动画根，根与子帧长提前对齐；除 `event_` 外的根标签定义动作，
  `anim_` 是可选前缀，`event_` 定义帧事件。不进行根发现或补帧。
- **静态 UI**：用 ExportAssets 命名 Shape、静态 Sprite 或原生按钮，编译导出及其依赖。
- **动态 UI**：允许纯矢量子动画，离线烘焙共同循环周期，具体限制见 UI 文档。

编译器按最终全部动作、皮肤变体、遮罩与 UI 帧裁剪资源，同步重建偏移。
CLI 会报告裁剪前后的网格数和资源载荷大小。

### 可选 Bevy 资产预处理

启用本库 `asset_processor` feature，使用 `AssetMode::Processed` 并加入
`VabAssetProcessorPlugin`。普通动画默认按 Animation 处理；UI 在 `.swf.meta` 中
指定 StaticUi 或 AnimatedUi。然后直接加载 `character.swf` 或 `background.swf#sparkles`。

Bevy 管理源文件和配置失效；`vab_processed_asset_path` 按编译器修订号隔离缓存。
发布时关闭处理器，只分发处理后资源及生成的元数据，保留相同逻辑加载路径。
完整接入、热重载和发布步骤见 [资产预处理文档](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/docs/asset-processing.md)。

## 开发与验证

本工程使用 crates.io 的 Bevy 和 vatf，不要求同级目录有依赖源码。开发和 CI 使用最新 stable Rust，不固定工具链版本；需满足 edition 2024 及 Bevy 0.20 的编译要求。

vatf 的接口和 VAB 格式需要配套；更新编译器导致格式或编译行为改变时，应重新生成资源。

需要使用尚未发布的源码时，宿主项目也可以通过 Git 引用本库：

```toml
[dependencies]
bevy = { version = "0.20", default-features = false, features = ["2d", "ui_bevy_render"] }
bevy_flash = { git = "https://github.com/aojiaoxiaolinlin/bevy_flash.git" }
```

```powershell
cargo test --lib --tests
cargo test --features asset_processor --test asset_processing
cargo clippy --all-targets -- -D warnings
cargo fmt --check
cargo check --no-default-features --lib
```

推送到 `main` 或提交以 `main` 为目标的 PR 时，**CI** 工作流使用最新 stable Rust，检查格式、无默认功能的库构建、默认功能测试、资产预处理测试，以及所有目标和功能的 Clippy。格式不通过时在本地运行 `cargo fmt --all` 后提交。

默认 `ui` feature 启用 Bevy UI；只使用世界动画时可禁用默认 features。GPU 测试需要图形适配器，默认忽略，不会创建系统窗口：

```powershell
cargo test --test render_gpu ui:: -- --ignored --test-threads=1
cargo test --test render_gpu filters:: -- --ignored --test-threads=1
cargo test --test render_gpu instances:: -- --ignored --test-threads=1
```

`render_gpu` 中的 `benchmarks::` 是普通 GPU 测试分组，用于截图导出和跨动画批处理诊断，并非 `cargo bench` 基准目标。它们默认忽略，需要 GPU；运行前查看测试自身的素材和耗时要求。
部分开发测试依赖本仓库 `assets/` 中的源 SWF，这些素材不是宿主使用插件的运行依赖。当前静态文本测试引用的 `assets/123620.swf` 未包含在仓库中，缺失时该测试会跳过，因此 CI 通过不代表已验证该素材的静态文本加载。

## 发布版本

发布到 crates.io 和创建 GitHub Release 分开进行。先更新 `Cargo.toml` 版本，提交并推送全部修改，再发布库及推送版本标签。例如当前版本为 `0.4.0`：

```sh
cargo publish --dry-run
cargo publish
git tag -a v0.4.0 -m "Release bevy_flash 0.4.0"
git push origin v0.4.0
```

若该版本已发布到 crates.io，只需推送标签。**Release** 工作流要求标签与清单版本一致，复用 CI 的格式、测试和 Clippy 检查，再执行 `cargo package --locked` 验证发布包，最后创建 GitHub Release，附带 `.crate` 源码包和 SHA-256 校验文件。`.crate` 是可解压的库源码包，本库没有独立可执行程序。

工作流使用 GitHub 自动提供的令牌，无需额外 Secret。带有 `-` 后缀的版本会标记为预发布。也可以在 Actions 页面手动运行 **Release** 验证并下载打包产物；手动运行不创建 Release。crates.io 仍由上述 `cargo publish` 命令发布。

## 文档与边界

- [架构与代码入口](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/docs/architecture.md)
- [播放 API 与动作链](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/docs/playback-api.md)
- [矢量 UI、动态 UI 和按钮](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/docs/vector-ui.md)
- [SWF 资产预处理与发布](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/docs/asset-processing.md)
- [坐标、原点与待定锚点方案](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/docs/coordinates-and-origin.md)
- [实现计划与验证记录](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/docs/implementation-plan.md)

支持 vatf 手动转换与可选的 Bevy 资产预处理；预处理后仍使用相同的 VAB 加载器。顶层 Camera2d 主渲染目标的精确屏幕颜色混合（需读取主帧缓冲；离屏/UI 及嵌套隔离层已完整支持 9 种复杂混合）、按钮精确命中和键盘焦点样式尚未实现。UI 暂限矢量资源；按钮状态暂限静态子树。完整限制与配置见对应文档。

## Compatibility

| Bevy | bevy_flash |
|---|---|
| 0.17 | 0.1 |
| 0.19 | 0.2 |
| 0.20 | 0.3 - 0.4 |

## 版权与第三方美术资产声明

本仓库中的源代码、文档等内容，除非另有说明，版权归 aojiaoxiaolinlin 所有，可按 [MIT](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/LICENSE-MIT) 或 [Apache-2.0](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/LICENSE-APACHE) 许可证使用。

本仓库 `assets/` 中的第三方美术素材及 `docs/images/` 中涉及第三方美术内容的效果图，相关美术内容版权归原权利人所有，不属于上述源代码许可证的授权范围。这些素材用于开发测试和效果展示；本项目不授予原作品的使用许可，其他使用需自行确认相应授权。

### 动作坐标导入

SWF 转换默认保留根放置平移，包括作者用于动作对齐的补偿。
若素材将各动作独立摆在舞台不同位置，可显式归零：

```sh
vatf assets/spirit2159src.swf --normalize-clip-start -o assets/spirit2159src.vab
```

现有动作示例 VAB 已使用归零方式烘焙，重生成时加此参数以维持坐标。
Bevy 资产处理器共享 `SwfCompileSettings::root_translation`，默认 `Preserve`；
需要归零时选 `NormalizeClipStart`。详见 [坐标与锚点](https://github.com/aojiaoxiaolinlin/bevy_flash/blob/HEAD/docs/coordinates-and-origin.md)。
