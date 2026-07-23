# ProgressBar 速率显示 Specification

## Overview

为 `ProgressBar` 增加吞吐速率（items/second）显示能力，复用既有已耗时计时，默认关闭，开启后在进度条尾部追加 `X.X it/s`。

## ADDED Requirements

### Requirement: 速率显示开关

`ProgressBar` SHALL 提供默认关闭的 `option::ShowSpeed` 开关，关闭时输出与原生一致。

**Priority**: P0 (Critical)

**Rationale**: 默认关闭保证向后兼容，存量代码行为不变。

#### Scenario: 默认关闭与开启

Given 一个默认构造的 `ProgressBar` 和一个开启 `option::ShowSpeed{true}` 的 `ProgressBar`
When 二者均设置进度并渲染
Then 默认构造者不含速率文本
And 开启者 postfix 追加 `X.X it/s`

---

### Requirement: 速率计算与除零防护

实现 SHALL 以「每秒已处理项数」计算吞吐并渲染为 `X.X it/s`；已耗时间或已处理项数为零时 SHALL 渲染 `0.0 it/s` 而非崩溃。

**Priority**: P0 (Critical)

**Rationale**: 除零会导致崩溃，必须防护。

#### Scenario: 稳定速率

Given 进度 `45`、`max_progress` `100`、已耗时 `9` 秒
When 开启速率显示并渲染
Then postfix 显示 `5.0 it/s`

#### Scenario: 除零防护

Given 进度 `0`（已耗时 `3` 秒），或进度 `1`、已耗时 `0` 纳秒
When 开启速率显示并渲染
Then postfix 显示 `0.0 it/s`
And 程序不崩溃

#### Scenario: 递减进度

Given 一个 `ProgressType::decremental` 的 `ProgressBar` 从 `max_progress` 递减至 `0`
When 随进度递减而渲染
Then 吞吐 SHALL 反映已处理项数，随接近完成而增大

#### Scenario: 大吞吐不换算单位

Given 已处理项数 `1000000`、已耗时 `0.001` 秒
When 开启速率显示并渲染
Then postfix 按原值渲染为 `1000000000.0 it/s`
And SHALL NOT 换算为 K/M
