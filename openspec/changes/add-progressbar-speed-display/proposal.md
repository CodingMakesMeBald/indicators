## Why

indicators 在 `ProgressBar` 上已提供已耗时（`option::ShowElapsedTime`）与剩余时间（`option::ShowRemainingTime`）显示，但没有吞吐速率显示：使用者无法直观看到「每秒处理多少项」。新增 `option::ShowSpeed`（items/second）以一个纯增量、默认关闭的小改动填补该空白，不改变任何既有行为。

## What Changes

- 为 `ProgressBar` 新增 `option::ShowSpeed` 开关（默认关闭），关闭时输出与原生完全一致。
- 按「每秒已处理项数」计算吞吐（对递减进度同样反映已处理项数），渲染为 `X.X it/s`（保留 1 位小数），大吞吐不换算 K/M。
- 除零防护：尚无已耗时或尚无已处理项数时输出 `0.0 it/s`，程序不崩溃。
- 向后兼容：开关默认关闭，既有公开 API 与输出行为不变。

## Capabilities

### New Capabilities

- `progressbar-speed-display`: 在 `ProgressBar` 上展示吞吐速率（items/second），含开关、除零防护、递减进度与大吞吐不换算单位。

### Modified Capabilities

无（`openspec/specs/` 当前为空，无既有 capability 的需求被改动）。

## Impact

- **受影响代码**：`include/indicators/setting.hpp`（新增 `ShowSpeed` 选项）、`include/indicators/progress_bar.hpp`（选项接入、速率计算与渲染）；`include/indicators/details/stream_helper.hpp` 可选（仅当抽出速率格式化助手时）。
- **公开 API**：仅新增 `option::ShowSpeed`；不改动既有公开接口；默认关闭保证向后兼容。
- **依赖 / 系统**：无新增依赖，仅使用已包含的 `<chrono>` 与 `<iomanip>`。
- **测试**：终端人工验证 `specs/progressbar-speed-display/spec.md` 全部 GIVEN/WHEN/THEN 场景；C++17 下编译通过。
