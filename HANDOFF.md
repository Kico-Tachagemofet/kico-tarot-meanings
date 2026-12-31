# 给舒望：Kico 塔罗牌意 DLC v1.1.0 接入交接

版本：2026-12-31 · 数据包 v1.1.0（32 张：大阿卡纳 22 张＋权杖数字牌 1–10）· 读取器 v1.1.0 · Anchor Check v4.3.5 · 量化塔罗 v3.4

两套解读已同步升级至读取器 v1.1.0，向后兼容旧版 `kico-major-arcana` v1.0.0（22 张），并支持渐进覆盖包 `kico-tarot-meanings` v1.1.0（32 张）及未收录小牌／宫廷牌的权杖范式推演。

## 需要接上的行为

网站侧建议保留 `kico-major-arcana@1.0.0` 供历史存档回读，同时将新抽取与切换默认指向 `kico-tarot-meanings@1.1.0`：

```json
{
  "meaning_pack": {
    "enabled": true,
    "pack_id": "kico-tarot-meanings",
    "version": "1.1.0"
  }
}
```

切换只重新解读受影响步骤，不能触发重新抽牌，也不能修改已有随机记录。在 `v1.1.0` 下，五位置分读均按本堆隔离接收数据卡与分读 brief 的 DLC 规则节（火位突出权杖一至十带入完整双段正文，其余未收录小牌／宫廷牌按权杖牌组四条标尺推演），阶段缓存键在 `v1.1.0` 下覆盖 `p-fire`～`p-major` 及后续合并步骤（旧 `~kico-major-arcana@1.0.0` 存档保持原键兼容）。

## 下载与许可

- [牌意包](https://github.com/Kico-Tachagemofet/kico-tarot-meanings)：安装 v1.1.0。
- [Anchor Check](https://github.com/Kico-Tachagemofet/symbol-anchor-check)：使用 v4.3.5 或之后兼容版本。
- [量化塔罗](https://github.com/Kico-Tachagemofet/statistical-tarot-elemental-reading)：使用 v3.4 或之后兼容版本。

牌意正文和标签采用 **CC BY-NC-SA 4.0**，作者 **Kico**；软件读取器采用 MIT。
建议界面署名为「Kico 塔罗牌意 v1.1.0 · CC BY-NC-SA 4.0」。

## Anchor Check（v4.3.5）

```bash
python phase3_unfold.py saved-spread.json --meanings-pack /installed/kico-tarot-meanings
python phase3_unfold.py saved-spread.json --no-meanings
```

- 主牌和补牌中凡属包内已收录身份（22 张大牌 ＋ `ace_wands`～`10_wands`）均去重写入 `author_meanings[card_id]` 并设 `per_card[].author_meaning_ref`；
- 尚未收录定制牌意的其余 46 张标准小牌与宫廷牌不设 `author_meaning_ref`、不报错，在 Phase 3.5 读取 `addons/symbol-field-weighing/references/minor-derivation-from-wands.md` 按权杖推演标尺解读；奇迹牌继续走 `miracle-anchor-addon`。

## 量化塔罗（v3.4）

- `enrich_statistics()` 对全部五堆突出牌（偏多与偏少）检查包内覆盖：大牌写入 `major_meaning` 与 `authored_meaning`，已收录小牌（当前为火位 `ace_wands`～`10_wands`）写入 `authored_meaning`；
- `write_position_cards()` 按本堆实际加载的突出牌输出 `牌意 DLC` 状态行（不把火位已加载 ID 泄漏到大阿卡那位数据卡），未收录卡牌标明「牌意待完善（按权杖牌组推演方式解读）」；
- `references/position-brief.md` 末尾已自包含 `meaning_use` 格式要求与待完善小牌／宫廷牌的四条权杖推演标尺。

## 不用 Python 时（JS 读取器契约 v1.1.0）

读取 `manifest.json`，核对 `schema_version = 1`：
- `coverage === "major_arcana"`：精确校验 22 个 `MAJOR_IDS`（兼容 v1.0.0）；
- `coverage === "partial"`：校验包含全部 22 个 `MAJOR_IDS`、所有 ID 属于 78 张标准 Book T 稳定 ID 白名单，且与 `covered_groups` 声明的牌组集合完全一致（v1.1.0 为 `["major_arcana", "wands_pips"]` 共 32 张）；
- `coverage === "full_78"`：精确校验全部 78 张标准 Book T 稳定 ID。

逐张核对 UTF-8 正文 SHA-256。启用时缺包、缺卡、校验不符均抛 `MeaningPackError`，不静默退回基础解释。

## Token

全部 32 张正文为 **13,816（`o200k_base`）/ 20,106（`cl100k_base`）token**。每次只按本次突出／抽到的去重卡牌计入。
