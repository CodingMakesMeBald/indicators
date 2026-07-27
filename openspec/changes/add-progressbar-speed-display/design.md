# Design: ProgressBar 速率（ShowSpeed）显示

## Context

`ProgressBar` 已经会算已耗时（给 `ShowElapsedTime` / `ShowRemainingTime` 用）：首次渲染记下起始时间，之后每次渲染刷新已耗时。这次复用这套加个速率，不开新计时。

约束：C++17 header-only；不加 `.cpp`、不加依赖；新选项默认关；不动其他进度组件。

## Goals / Non-Goals

Goals: 加 `option::ShowSpeed`，输出 `X.X it/s`，默认关；复用已有计时。
Non-Goals: 可配置单位；速率平滑；改其他进度组件；加 `.cpp` 或依赖；固定括号位置格式与完成冻结（deferred 至 P1）；不得引入 `last_speed_text_` 等冻结缓存字段（P1 deferred，本变更不实现）。

## Decisions

### Decision 1: 独立加 `option::ShowSpeed`，不并入 `ShowRemainingTime`
Rationale: 速率和 ETA 是两回事，用户可能只要其中一个。
Alternatives: 带单位选择器的 `ShowRate`--超出范围，否决。

### Decision 2: 复用已有的已耗时计时，不加新时钟
Rationale: 一个时钟源，已耗时/剩余/速率三者才一致；新时钟会漂移。
Alternatives: 专用速率时钟--多余状态，否决。

### Decision 3: 速率 = 每秒已处理项数，渲染 `X.X it/s`（1 位小数）；递减进度按已处理项数算；大数不换算 K/M；除零时取 `0.0 it/s`（不崩溃）
Rationale: 1 位小数跟 `tqdm` 一致，好认也好测；除零取 `0.0 it/s` 比留空或崩溃更稳。
Alternatives: 自适应有效数字 / 自动换算 K-M / 除零时崩溃--都更复杂或更危险，否决。

## Risks

- 速率会抖（单点算）--MVP 接受，以后可加 EMA。
