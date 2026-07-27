## 1. 选项注册

- [ ] 1.1 在进度条选项集中新增 `ShowSpeed`，默认关闭
- [ ] 1.2 使 `option::ShowSpeed` 可用于 `ProgressBar` 构造
- [ ] 1.3 确认未传入 `ShowSpeed` 的 bar 行为与现状一致

## 2. 吞吐计算

- [ ] 2.1 按「每秒已处理项数」计算吞吐
- [ ] 2.2 对递减进度，已处理项数 = `max_progress - progress_`（不得直接用 `progress_`）
- [ ] 2.3 除零防护（尚无已耗时或已处理项数时）保证不崩溃
- [ ] 2.4 格式化为保留 1 位小数的 `X.X it/s`，大吞吐不换算 K/M

## 3. 渲染

- [ ] 3.1 开启时在 postfix 追加速率文本；关闭时不追加

## 4. 验证

- [ ] 4.1 C++17 下编译通过
- [ ] 4.2 人工验证 `specs/progressbar-speed-display/spec.md` 全部 GIVEN/WHEN/THEN 场景
- [ ] 4.3 `openspec validate add-progressbar-speed-display` 无警告
- [ ] 4.4 回归：关闭 `ShowSpeed` 时输出与未改动库逐字节一致
- [ ] 4.5 确认未引入 `last_speed_text_` 等冻结缓存字段（P1 deferred，本变更不实现）
