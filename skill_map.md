# 子 skill 地图（脚本不随本 skill 复制）

五个子 skill 均为用户级，位于 `~/.workbuddy/skills/`。本文件只列入口、关键脚本与参数；详细步骤读对应子 skill 的 `SKILL.md`，不要在此重写。

## 1. bilibili-video-extract

**何时进**：有 B站／在线视频链接，需要转写稿、结构化笔记或 A4 打印件。

**核心链路**：`bili_probe.py` 探测 → `bili_audio.py` 下载转 WAV → `asr_transcribe.py` 本地 ASR → 人工校订 → 结构化笔记 → `md2spec.py` → `render_a4.py` / `autofit_a4.py` → `a4_verify.py`。

**脚本**：`bili_probe.py`、`bili_audio.py`、`asr_transcribe.py`、`gen_notes.py`、`md2spec.py`、`autofit_a4.py`、`a4_verify.py`、`render_a4.py`、`build_a4.py`、`build_review.py`、`fast_range_dl.py`、`run_pipeline.py`、`setup_model.py`。

**关键参数**：
```bash
python scripts/asr_transcribe.py --wav <wav> --outdir <dir> \
  --backend faster-whisper --fw-model "<ct2模型绝对路径>" --prompt "<短领域词>"
```

**交接物**：`<主题>_内容提取.md`、`转写_原始ASR.md`、`spec.json`、A4 三件套。

## 2. bilibili-wechat-series

**何时进**：已有结构化笔记，要做脱敏改写、系列拆分、公众号 HTML、金句卡、封面。云端环境见 `bilibili-wechat-series/references/cloud_mode.md`（该子 skill 自带，不随本包发布）。

**核心链路**：阶段二脱敏 → 阶段三拆篇 → 阶段四 HTML → 阶段五金句卡 → 阶段六封面。

**脚本**：`desensitize.py`、`gen_wechat_html.py`、`gen_quote_cards.py`、`gen_cover.py`、`_browser.py`、`check_env.py`、`prepare_upload.py`、`cloud_bootstrap.sh`、`subset_font.py`、`pack_cloud.py`。

**关键参数**：
```bash
python scripts/gen_wechat_html.py --dir <公众号系列目录> --series "<系列名>"
python scripts/gen_quote_cards.py --cards <cards.json> --outdir <dir> \
  --brand "<系列名>" --foot "<来源>" --seal "<印章>"
python scripts/gen_cover.py --img <意象底图> --title "<标题>" --sub "<副题>" \
  --source "<来源>" --brand "<系列名>" --seal "<印章>" --out <封面.png>
```

**注意**：`gen_wechat_html.py` 会合并连续 `> ` 引用，末尾「配图建议／导航／声明」连写会吞掉 `.nav`/`.foot`。生成副本时剔 `.note` 并插空行。

## 3. bilibili-to-xhs-wechat

**何时进**：用户要双平台（小红书＋公众号）分轨内容，或要一套「语义校正 → 去仿写 → 去重 → 去 AI → 形式判断」的完整改写规范。

**核心链路**：S0 字段单 → S1–S2 探测转写 → S3 抽素材 → S4 语义校正 → S5 去仿写 → S6 去重 → S7 去 AI → S8 表达优化 → S9 形式判断 → S10 配图决策 → S11 分轨改写 → S12 清单终检。

**资源**：`scripts/init_project.py`、`assets/field_schema.yaml`、`assets/templates.md`、`assets/pre_publish_checklist.md`、`references/workflow_steps.md`、`references/rewrite_rules.md`、`references/form_and_images.md`、`references/platform_specs.md`。

**边界**：本 skill 只做编辑层加工，不重写脚本——探测／ASR 调 `bilibili-video-extract`，HTML／卡片／封面调 `bilibili-wechat-series`，查重终检调 `wechat-series-release-polish`。

## 4. wechat-series-release-polish

**何时进**：已成稿、发布之前；或用户说「准备发文」「再次查重」「去模板腔」。

**核心链路**：确认范围 → 建改前基线 → 人工复核语义重复 → 逐篇重写 → 写对照说明 → 重渲染／出合集／终检。

**脚本**：
```bash
python scripts/dedupe_scan.py <series_dir> --json baseline.json
python scripts/dedupe_scan.py <series_dir> --compare baseline.json
python scripts/build_release_bundle.py <series_dir> --out <合集.md> --title "<标题>" --note "<版本>"
python scripts/verify_release.py <series_dir> --expect-total <N+1> [--pattern "[01][0-9]*.md"]
```

**资源**：`references/ai_tells.md`、`references/case_study.md`、`assets/查重说明_模板.md`。

## 5. human-voice-zh

**何时进**：任何中文成稿的语气改写与自检，独立于视频场景。公众号文章、个人网站文案、段落、文末总结都可用。

**脚本**：
```bash
python scripts/voice_check.py <文件或目录> --json baseline.json
python scripts/voice_check.py <文件或目录> --compare baseline.json
```

**资源**：`references/style_rules.md`（六条硬约束的详细改法、正反例、口语尺度、编校硬伤清单）。

## 交叉引用关系

```
bilibili-video-extract  ← 委托 ←  bilibili-wechat-series
        ↑                              ↑
        └──── 复用 ──── bilibili-to-xhs-wechat ──── 复用 ───→ wechat-series-release-polish
                              │
                              └── 文风规则以 human-voice-zh 为准
```

五个 skill 保持独立可用；本总入口只负责路由与收口。修改任一子 skill 的规则时，检查是否与总入口 SKILL.md 的「统一硬规则」冲突。
