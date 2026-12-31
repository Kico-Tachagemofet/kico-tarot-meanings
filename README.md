# Kico 塔罗牌意 DLC v1.1.0

由 Kico 审订的中文塔罗牌意正文与对应标签（当前收录 **32 张**：22 张大阿卡纳 ＋ 权杖数字牌一至十；其余牌组与宫廷牌渐进审订中）。
作为可选资料包，供 [Symbol Anchor Check](https://github.com/Kico-Tachagemofet/symbol-anchor-check)（v4.3.5+）
和[量化塔罗](https://github.com/Kico-Tachagemofet/statistical-tarot-elemental-reading)（v3.4+）读取。

正文保留各牌的核心动作、条件分支与表达不畅形态；加载后参与牌意理解、场域称重与候选检验。
尚未收录作者正文的其余小牌与宫廷牌在消费者侧按权杖牌组确立的四条推演标尺结合 Book T 属性解读。
本包不提供抽取功能，不改动抽到的牌、不决定统计显著度，也不替代解释者的判断。

## 安装与开关

下载完整仓库或固定版本的 release，保留 `manifest.json` 与 `cards/` 的位置。
两套消费者均支持 `--meanings-pack <本包目录>` 与 `--no-meanings`。
公开安装默认关闭；启用但文件缺失、已声明牌组不完整或校验不符时明确失败。

牌意正文由本包独立维护；消费者只内置读取器，不捆绑正文。
更新本包不会自动覆盖已保存报告。复核旧报告时使用其记录的版本。

## 包内容与身份

- `cards/`：32 张牌的完整正文及标签（`atu_00_fool`～`atu_21_universe` 共 22 张大牌，`ace_wands`～`10_wands` 共 10 张权杖数字牌）。无私有讨论、审核日志、历史版本链接或案例。
- `manifest.json`：整包版本、渐进覆盖声明（`coverage: "partial"`, `covered_groups: ["major_arcana", "wands_pips"]`）、单牌版本、固定身份、文件校验值、作者及许可。
- `card_meanings.py`：标准库读取器 v1.1.0（兼容 v1.0 `major_arcana` 包与渐进 `partial` / `full_78` 包），两套消费者内置同版本副本。
- `HANDOFF.md`：给网站维护者的接入约定与验收方法。

固定身份使用 Book T ID。力量是 `atu_11_fortitude`，正义是 `atu_08_justice`，权杖一至十是 `ace_wands`、`2_wands`…`10_wands`。
正文标题中的罗马数字按原稿保留，不能用标题编号代替身份匹配。

每次只向模型传入相关牌意：Anchor Check 加载主牌和补牌中已收录的卡牌，并按身份去重；
量化塔罗加载进入解读的已收录突出牌（包括偏多和偏少，按各自位置数据卡隔离输出）。
补牌的原有父位作用不变；读取牌意不会把补牌提升为全场主位。

## Token

`manifest.json` 每张牌的 `tokens` 是对该 Markdown 文件的本地实测，
提供 `o200k_base` 与 `cl100k_base` 两种口径。整包 32 张分别为 **13,816 / 20,106** token（其中 22 张大牌为 8,668 / 12,603，10 张权杖数字牌为 5,148 / 7,503）。
没有启用时不传正文；使用几张就按去重后的实际文本计数。

这些数字不包含包信息、提示词、其他符号或输出，不能直接当作 Claude 的 token。
网页可先显示本包文本增量，再用所选模型的官方计数接口核对完整请求。
多次模型调用应分别计数，不把一次资料载入当成整条工作流的总费用。

## 许可与署名

`cards/`、`manifest.json` 中的牌意与对应资料，以及本包说明文档：
**Copyright © 2026 Kico — CC BY-NC-SA 4.0**。
请署名 Kico、链接本仓库与许可、标明改动；改作采用同一许可。
商业使用需另行获得权利人授权。见 [LICENSE-CONTENT](LICENSE-CONTENT)。

读取器 `card_meanings.py` 及测试代码采用 MIT，见 [LICENSE-CODE](LICENSE-CODE)。
读取器的 MIT 许可不改变牌意正文的 CC BY-NC-SA 4.0 许可。

推荐署名：**Kico 塔罗牌意 v1.1.0 · Kico · CC BY-NC-SA 4.0**。
