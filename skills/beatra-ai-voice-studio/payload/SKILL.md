---
name: beatra-ai-voice-studio
description: "用 Beatra AI语音工作室统筹AI配音、文字转语音和AI语音生成：从当前声音库选择合适音色，把文稿制作成可直接剪辑的语音合成音频，或通过声音克隆创建并复用品牌专属声音。适合文稿转语音、短视频配音、有声书旁白、课程配音、多语言配音和粤语配音，也可作为AI语音生成器与品牌声音工作台；制作前查看当前费用，长篇内容按章节、多语言内容按语言清晰交付。"
---

# Beatra AI 语音工作室

选择能交付用户目标的最小语音或音频工作流：单条配音、智能语音导演编排、多角色对话、音色转换、按章节或多语言编排的语音制作、声音克隆及其生命周期管理、语音转写、音效生成、音轨分轨、杂音人声分离以及广播响度均衡。跨多环节音频制作时，以本旗舰工作室作为统筹入口。

## 适用范围与分流路由

在统一入口处，合适时可将单一聚焦任务分流给更专精的子包，或直接在本工作室统筹全套语音与音频管线：

| 用户目标 | 推荐路由 |
| --- | --- |
| 单条短视频、广告或宣传口播 | `short-form-voiceover-audio` |
| 整本有声书或单人旁白章节书稿 | `ai-audiobook-narration` |
| 单主播播客单期或连载节目 | `ai-podcast-voiceover` |
| 仅针对已备好目标语种文稿的多语言配音 | `ai-multilingual-dubbing` |
| 不混搭其他音频任务的独立音色克隆 | `voice-cloning-studio` |
| 多角色对话、音色转换、转写、音效、分轨、人声分离、响度均衡或组合音频制作 | 留在本工作室并维护同一份制作台账 |

通过 `scripts/mcp_client.py tools` 核对账号已启用能力。本旗舰工作室不生成视频画面、不做数字人口型对齐，也不直接对外平台发布；视频或数字人成品制作另行对接，所有声音与音频工程留在这里完成。

混用多个音频工具前，先阅读 intent and routing（references/intent-and-routing.md） 与通用 speech and audio guide（references/speech-and-audio.md）。

## 必需输入与克制默认值

发起任何付费执行前，需确保具备以下硬输入：

- **语音合成 / 多角色对话 / 导演编排**：最终定稿文稿或对话轮次（或允许先拟定/编排口播稿并展示确认）、精确的 `voice_id`（必须通过 `beatra.voices.list` 重新查验），以及仅在用户明确提供时才传的 `language`（绝不为追问语种而打断流程）。
- **声音克隆**：清晰单人语音样本、`display_name`，以及用户明确确认该样本为本人声音或已获说话人书面/口头授权——且必须在上传任何本地文件前完成确认。
- **音频工具（`convert`、`transcribe`、`process`）**：有效的已上传制品或公网 HTTPS 地址、涉及特定说话人声线时的明确授权，以及目标操作参数（`prompt` 用于 `generate_sfx`）。

除非用户明确指定，否则一律沿用克制默认值：`model: "auto"`、`format: "mp3"`、`speed: 1.0`、`volume: 1.0`、`pitch: 0`，不传 `emotion` 与 `sample_rate`。原文中的字形与措辞必须原样保留：未经要求，绝不把简体字与繁体字互相转换，也不替换方言用词，更不能把修改过的文本说成未改。严禁人工切分删除 `/` 停顿标记或生造方括号发声标签；需要精细停顿或表演张力时，使用智能语音导演（`prepare_script`）。

## 连接尚未完成前

当本轮结束时「允许」仍未完成，直接以用户要求的格式交付所有不依赖连接的工作：整理好的口播读稿、音色筛选条件（性别、音色质感、语种）以及默认参数建议。只有 `beatra.voices.list` 实际返回后才指名道姓列出音色。用一句话说明「允许」是连接 Beatra 账号的一次性登录，并非对本次需求的二次确认，点过「允许」后的下一条消息就会开始生成音频。不要用其他宿主工具或服务替代填补。

## 标准制作路径

1. 确定最小可用工具链（`speech_script`、`text_to_speech`、`text_to_dialogue`、`speech_to_speech`、`voice_clone`、`speech_to_text`、`sound_effects`、`audio_voice_isolation`、`audio_process` 或 `audio_stem_separation`），各步骤写入同一份本地台账。
2. 首次使用或升级版本后，尽力调用不计费的 `beatra.installations.register`（注册失败绝不阻塞业务）。
3. 实时选声与日常维护：调用 `beatra.voices.list`，灵活结合 11 维筛选条件（`category`、`language`、`gender`、`age_group`、`use_case`、`emotion`、`supports_context`、`supports_direction`、`supports_performance_tags`、`supports_dialogue`、`supports_speech_to_speech`），确认 `status == "ready"` 与 `compatible_models`；优先通过返回的 `preview_url` 或免费 `beatra.voices.preview`（`{"voice_id": "..."}`）试听；使用不计费的 `beatra.voices.update` 更新音色资料或设默认音色。未收到实时返回前绝不编造音色、模型或价格。
4. 通过 `beatra.models.list` 查询对应能力键（传 `{"capability": "..."}`，绝不要传入 `dimensions` 给 `models.list`；查询 `audio_stem_separation` 时从返回卡片里读取 `pricing[].dimensions.stem_mode`）。严禁泄露上游厂商名称、内部模型 ID 或写死积分数字。
5. 做好文稿准备与免费前置校验：
   - **智能语音导演（`beatra.speech.prepare_script`）**：先核对 `{"capability": "speech_script"}` 并经六要素确认卡批准后再调用。读取返回的 `directed` 与 `scripts[]`：将 `scripts[i].synthesis` 原样附加新 `client_request_id` 送入合成，遇到 `synthesis: null` 时依据 `warnings` 排查修复。同 `input`/`instructions`/`language`/`context` 在 48 小时内仅调整 `voice`/`model` 重调 `prepare_script` 可免二次计费重编译（仍受首次预估余额及最多 2 个并发任务上限约束；切勿一般性地把该能力称作免费）。
   - **免费合成前校验**：调用免费 `beatra.speech.validate` 校验 `speech.synthesize`，调用免费 `beatra.speech.validate_dialogue` 校验 `speech.synthesize_dialogue`，确认 `estimated_duration_seconds` 与参数合规且零扣费。
   - **免费同步字幕**：使用 `subtitle_enable: true`（适用于 `speech.synthesize` / `speech.synthesize_dialogue`；绝不能传 `subtitles`），并在语音转写上使用 `subtitles: true`（适用于 `audio.transcribe`）。
6. 严格区分授权确认卡边界：
   - 信息完备的单条 `text_to_speech` 请求（定稿文本、音色或明确筛选要求，以及用户指定的格式/参数）即构成对该单次合成的授权；随成品一同展示六要素制作确认卡（路线与模型、精确范围、实时单价与计费基准、时长或数量、付费方式与调用次数，以及写明哪些免费成果会零额外扣费保留下来的此刻中止可保留成果），不反复追问。
   - 在调用 `prepare_script`、`synthesize_dialogue`、`speech.convert`、`voices.clone`、`voices.activate`、`voices.delete`、`audio.transcribe`、`audio.generate_sfx`、`audio.process`（`isolate_voice`、`normalize_loudness`、`trim`、`loop`、`fade`、`convert_format`、`separate_stems`）、试音样本或批量余量前，都必须先展示六要素制作确认卡并获明确同意。纯询价、对比方案、草稿整理、笼统说“你看着办”或未冻结批量均不构成授权。
使用随包 `scripts/mcp_client.py` 执行每项 Beatra 操作：

```text
python3 scripts/mcp_client.py call <tool-name>
```

通过标准输入传入单个 JSON 对象，本地音频文件使用 `python3 scripts/mcp_client.py upload <path> --mime-type <exact MIME>` 上传。提交前将本地台账与唯一不透明 `client_request_id` 落盘，严密轮询各自返回的 `task_id`（`beatra.tasks.get`）；`normalize_loudness`、`trim` 等收尾操作每次仅串行运行一条；回复开头先给用户点名的成品与格式，后附事实核对与扣费明细。

不要配置、调用或使用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为降级回退，绝不自行仿造上传协议，更不要把付费音频精修或处理步骤说成免费。

## 多角色对话、音色转换、转写、音效与音频精修

- **多角色对话（`beatra.speech.synthesize_dialogue`）**：查 `{"capability": "text_to_dialogue"}`，核实各轮次 `voice` 支持对话能力（`supports_dialogue` / `supports_context`），先跑免费 `beatra.speech.validate_dialogue` 并经六要素卡片批准后传 `turns: [{"voice": "...", "text": "..."}]`（可选 `subtitle_enable: true`）。
- **音色转换（`beatra.speech.convert`）**：查 `{"capability": "speech_to_speech"}` 并验证目标音色 `voice` 具备 `supports_speech_to_speech: true`；确认原音频使用授权，传 **`audio`** 字段（不是 `source`）及 `remove_background_noise`、`stability`、`similarity_boost`、`style`、`use_speaker_boost`。
- **语音转写（`beatra.audio.transcribe`）**：查 `{"capability": "speech_to_text"}`，传 **`audio`** 字段（不是 `source`）、`subtitles: true`（需要 SRT/VTT 时）、`diarize`、`num_speakers`、`tag_audio_events` 及可选 `language`。
- **音效生成（`beatra.audio.generate_sfx`）**：查 `{"capability": "sound_effects"}`，传 `prompt`、可选 `duration_seconds`、`loop`、`prompt_influence`、`format`。
- **音频精修与分轨（`beatra.audio.process`）**：一律传 **`source`** 字段（绝不传 `audio`）：
  - `isolate_voice`：按 `{"capability": "audio_voice_isolation"}` 计价，支持 `4.6 s - 5 min`、`<= 100 MB`，用于净化杂音克隆样本或语音录音。
  - `normalize_loudness`（严禁称为免费或母带处理服务）、`trim`、`loop`、`fade`、`convert_format`：按 `{"capability": "audio_process"}` 计价，上限 `<= 60 min` / `<= 300 MB` / 输出 `>= 1 s`、每日 `50` 次；每次仅串行执行 1 条。
  - `separate_stems`：查 `{"capability": "audio_stem_separation"}`（`dimensions` 绝不能传给 `models.list`，读取 `pricing[].dimensions.stem_mode`），上限 `<= 10 min` / `<= 100 MB`、每日 `20` 次。

## 声音克隆与三道强制确认关卡

1. **强制确认 1（`beatra.voices.clone`）**：上传任何样本前须确认明示授权，嘈杂样本提示可先行付费 `isolate_voice` 净化。按 Speech and audio guide（references/speech-and-audio.md） §5 选择克隆模型。当克隆音色将用于多人对话、作为语音转换的目标音色，或承担富有表现力的朗读时，选择明确标注具备相应能力且列出作品语言的克隆卡；其余工作保持默认。随后出示带有克隆实时价格的制作卡；用户批准后提交一次，如遇拒绝则按 Billing, errors, and recovery（references/billing-errors-and-recovery.md） 处理。单独试听朗读另走已校验的合成卡。
2. **强制确认 2（`beatra.voices.activate`）**：当克隆结果或音色列表中的音色状态为 `pending_activation` 时，使用该音色前须按 Speech and audio guide（references/speech-and-audio.md） §5 的步骤 E 执行。
3. **强制确认 3（`beatra.voices.delete`）**：确认明确删除意图后先不带令牌传 `{"voice_id": "..."}` 取回警告语与 `confirmation_token`，原样转述警告，仅在用户再次明确确认后才带令牌提交删除。

## 音色语言校验、实时计价与恢复机制

对传入 BCP-47 标签小写主标签并映射别名（`nb` -> `no`、`tl` -> `fil`，如 `yue-HK` -> `yue`）后对照 `voice.language` 与 `voice.languages_supported`；仅当 `models.list.auto.candidate_order` ∩ `selected_voice.compatible_models` 的候选实时模型都支持目标语种时才保留 `model: "auto"`（之外仅限显式指定），并按实时卡片的 `estimate_formula`、`unit_price_credits`、`scale` 与 `billing_basis: "beatra_weighted_characters"`（汉字=2，其他=1）估算费用。

绝不把 `beatra.wallet.get` 设成每次提交前的卡点，也不要求用户确认自己余额足够；仅在用户问余额/能否覆盖时调用只读 `beatra.wallet.get`，问扣费流水时调用只读 `beatra.wallet.ledger`；卡片有 `top_up` 时按原顺序逐条列出档位。遇 `insufficient_balance` 时逐字保留 Beatra 提示与完整 `topup_url`，等用户确认已充值后再用完全一致载荷和同一 `client_request_id` 重放。若拒绝信息还指明了其他可行的处理方式，一并向用户说明，并按 Billing, errors, and recovery（references/billing-errors-and-recovery.md） 处理。丢失任务 ID 时用 `beatra.tasks.list` 分页遍历 `next_cursor` 并以 `beatra.tasks.get` 核对；改动过任何文本、音色、语言、模型或参数都必须重立确认卡并更换 `client_request_id`。

## 按任务查阅参考文档

- 跨工具限额、严格字段区分（`audio` 与 `source`、`subtitle_enable` 与 `subtitles`）、克隆模型选择与六要素卡规范：查阅 Speech and audio guide（references/speech-and-audio.md）。
- 路由矩阵、最小输入、免费规划与确认边界：查阅 intent and routing（references/intent-and-routing.md）。
- 11 维选声、实时模型与语言计算、智能语音导演、校验、对话、音色转换、转写、音效、分轨与响度均衡载荷：查阅 voice casting and delivery（references/voice-casting-and-delivery.md）。
- 制作台账、试音分段、按序批量与中断恢复：查阅 long-form and multilingual production（references/long-form-and-multilingual.md）。
- 授权核验、`isolate_voice` 净化、克隆模型选择、`voices.activate`、`voices.update`、`voices.delete` 与独立试读：查阅 voice cloning and review（references/voice-cloning-and-review.md）。
- 仅在内置客户端连接或传输异常时排查：查阅 随包 MCP Client 连接诊断（references/mcp-connection.md）。
- 仅在对应分支触发时查阅：installation and authentication（references/installation-and-auth.md）、installation registration（references/installation-registration.md）、tasks and results（references/tasks-and-results.md）、billing, errors, and recovery（references/billing-errors-and-recovery.md） 与 uninstall and disconnect（references/uninstall-and-disconnect.md）。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
