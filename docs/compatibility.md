# 兼容矩阵（草稿）

状态：草稿 · 2026-12-25 · **不是承诺**。逐项等维护者确认后才能对外声称。

来源：[验证说明](verification.md) 的「验到了什么 / 没验什么」、[安装与市场发布](distribution.md)。

| 维度     | 已验                                                                | 未验 / 未知                                 |
| -------- | ------------------------------------------------------------------- | ------------------------------------------- |
| Harness  | 0.2.2-rc.3（精确）                                                  | 其他版本（0.3.0 是仓库未发布的迁移版）      |
| 宿主形态 | Web composition（真实 Harness Web，26 项 Browser 检查通过）         | 原生 Desktop（Electron 截图边界由测试替身） |
| 浏览器   | Chromium 系（验收用 `WEB_ANNOTATOR_BROWSER_CHANNEL=msedge/chrome`） | Firefox / Safari                            |
| 模型     | 官方 `dsh-llm-replay` 适配器                                        | 真实模型                                    |
| 页面     | 常规页面、Shadow DOM、滚动、明暗主题、全屏、窄窗口等（见验证说明）  | 其余页面类型未列                            |

## 当前结论

- 唯一主路径：**Harness 0.2.2-rc.3 + 带扩展的 Harness Web + Chromium**。
- 兼容矩阵**尚未定**；在维护者确认前不要扩大范围或对外声称。
