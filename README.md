<div align="center">

<img src="assets/banner.svg" width="100%" alt="aigc-skills: 把 AI 生图生视频，变成可以导演的事 · Direct AI image and video like a film crew.">

[![Skills](https://img.shields.io/badge/skills-9-16161D)](#skills) [![License: MIT](https://img.shields.io/badge/license-MIT-16161D)](LICENSE) [![Claude Code](https://img.shields.io/badge/Claude_Code-skills-E4533A)](#install) [![Codex](https://img.shields.io/badge/Codex-skills-E4533A)](#install)

</div>

我在 Claude Code 和 Codex 里导演 AI 生图、生视频时每天用的技能。从“想让观众感受到什么”开始，一步步聊成分镜、提示词、核对清单和后期音效。规则大多来自真实制作里的纠正和对比测试。

<sub>The skills I use every day in Claude Code and Codex to direct AI image and video work: from what the audience should feel to shots, prompts, checks and sound. Most rules come from corrections in real productions and side-by-side tests.</sub>

<a id="skills"></a>

## 技能 · Skills

<table>
<tr><td colspan="2"><b>规划</b> · <sub>Plan</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/long-video-workflow.svg" width="84" alt=""></td>
<td><a href="skills/long-video-workflow/SKILL.md"><b>long-video-workflow</b></a> · 长片<br>
半分钟以上、不止一场的片子：先定方向和每场要表达什么，再逐段设计、生成、接上前面检查；返工先找问题出在哪一层。<br>
<sub>For films longer than one scene: set the direction and what each scene says, then design, generate and check segment by segment.</sub></td>
</tr>
<tr>
<td width="96" align="center"><img src="assets/frames/aigc-learning-skill.svg" width="84" alt=""></td>
<td><a href="skills/aigc-learning-skill/SKILL.md"><b>aigc-learning-skill</b></a> · 看片<br>
设计镜头前先对齐想表达什么、希望观众有什么感受；推荐值得自己去看的片段，再围绕视点、信息揭示和镜头衔接讨论。<br>
<sub>Pins down what the audience should feel before any shot is designed, suggests clips to study, then talks viewpoint, reveals and cuts.</sub></td>
</tr>
<tr><td colspan="2"><b>设计</b> · <sub>Design</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/storyboard-preview.svg" width="84" alt=""></td>
<td><a href="skills/storyboard-preview/SKILL.md"><b>storyboard-preview</b></a> · 分镜<br>
把聊定的创意做成文字分镜表，构图复杂的镜头先画 SVG 构图明暗小样辅助出图；要看预览时再出预览图，或交给白模。<br>
<sub>Turns a settled idea into a shot table, sketches complex frames as SVG composition studies, and makes previews only when you ask.</sub></td>
</tr>
<tr>
<td width="96" align="center"><img src="assets/frames/white-model-animation.svg" width="84" alt=""></td>
<td><a href="skills/white-model-animation/SKILL.md"><b>white-model-animation</b></a> · 白模<br>
用三维白模、灰模预演机位运动、人物走位、遮挡和动作交接。只在复杂镜头需要连续空间验证时用。<br>
<sub>3D blocking with gray models to rehearse camera moves, staging, occlusion and hand-offs, for shots that need real space.</sub></td>
</tr>
<tr>
<td width="96" align="center"><img src="assets/frames/natural-emotional-performance.svg" width="84" alt=""></td>
<td><a href="skills/natural-emotional-performance/SKILL.md"><b>natural-emotional-performance</b></a> · 表演<br>
悲伤、愤怒、恐惧、激动这类强情绪戏，从身体、声音、语言节奏和双方的反应去设计，让人物不像在念稿。<br>
<sub>Designs believable acting for strong emotions through body, voice, rhythm and the other person&#x27;s reactions.</sub></td>
</tr>
<tr><td colspan="2"><b>生成</b> · <sub>Generate</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/image-prompt.svg" width="84" alt=""></td>
<td><a href="skills/image-prompt/SKILL.md"><b>image-prompt</b></a> · 生图<br>
把口语里的画面想法转成机位、景别、构图、镜头、景深、布光和色彩这些摄影语言，再按要求调用生图模型出图。<br>
<sub>Turns a spoken picture into photographic language (camera, framing, lens, light, color) and generates the still.</sub></td>
</tr>
<tr>
<td width="96" align="center"><img src="assets/frames/video-prompt.svg" width="84" alt=""></td>
<td><a href="skills/video-prompt/SKILL.md"><b>video-prompt</b></a> · 视频<br>
先讨论演法和摄影，再把聊定的片段写成 Seedance、可灵、MiniMax 等模型的提示词；参考图、关键帧、几次生成之间怎么接都有固定做法。<br>
<sub>Talks acting and camera first, then writes prompts for Seedance, Kling, MiniMax and more, with set rules for references, keyframes and joins.</sub></td>
</tr>
<tr><td colspan="2"><b>检查和收尾</b> · <sub>Check &amp; finish</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/image-spec-check.svg" width="84" alt=""></td>
<td><a href="skills/image-spec-check/SKILL.md"><b>image-spec-check</b></a> · 核对<br>
把生图要求整理成只保留当前版本的清单，出图后按清单逐项裁出局部核对；左右手、持物、数量这类易错处不再漏到你面前。<br>
<sub>Keeps one current checklist of your image requirements and crop-checks every output against it: hands, props, counts, direction.</sub></td>
</tr>
<tr>
<td width="96" align="center"><img src="assets/frames/post-production-sound.svg" width="84" alt=""></td>
<td><a href="skills/post-production-sound/SKILL.md"><b>post-production-sound</b></a> · 音效<br>
按画面设计声音事件，分层生成或挑选音效，再贴画混音；解决声音单薄、不对拍、切镜断声。<br>
<sub>Designs sound events from the picture, layers generated or picked effects, and mixes them tight to every cut.</sub></td>
</tr>
</table>

> 不必每次走完全部流程。一两分钟、不止一场的片子从 long-video-workflow 开始，它写明了每一步该调用哪个技能；只有一场的短片段，直接用 storyboard-preview 和 video-prompt。
>
> <sub>You rarely need every step. Start a one- or two-minute, multi-scene film with long-video-workflow, which says which skill each step calls; for a single scene, go straight to storyboard-preview and video-prompt.</sub>

<a id="install"></a>

## 安装 · Install

**让 AI 帮你装**：把这句话发给 Claude Code 或 Codex，默认装上这里的全部技能；只想装其中几个，就在后面写上名字。

```text
帮我安装这个仓库里的技能：https://github.com/chipfighter/aigc-skills
```

<sub>Or in English: “Install the skills from https://github.com/chipfighter/aigc-skills”. Add names to install only some.</sub>

这些技能互相调用（比如 long-video-workflow 会叫 storyboard-preview 和 video-prompt），整套一起装最省事。 <sub>They call each other, so installing the whole set is easiest.</sub>

**手动装**：把 `skills/` 里要用的文件夹整个复制过去，然后重开一个会话。

| 客户端 · Client | 复制到 · Copy into |
|---|---|
| Claude Code | `~/.claude/skills/<名字>/` |
| Codex | `~/.agents/skills/<名字>/` |

<details>
<summary>给安装它的 AI · For the installing agent</summary>

只装 `skills/` 下的文件夹，每个都整个复制，里面的文件一个不落；仓库里其他东西不用装。用户没说装哪个就全部装上。目标位置已有同名文件夹时，先问用户是覆盖还是保留。装完提醒用户重开会话。

<sub>Install only the folders under `skills/`, each copied whole with every file inside; nothing else in the repo is needed. Install all of them unless the user named some. Ask before replacing a folder of the same name, and remind the user to start a new session.</sub>

</details>

## 需要什么 · Requirements

- 生图、生视频工具：用哪家都行，没有时技能会把提示词交给你自己去生成。<sub>Any image or video model; without one, you get the prompts.</sub>
- Python 3 和 Pillow：image-spec-check 拼核对图、video-prompt 画运镜路线时用；没有 Pillow 时退回 ffmpeg。<sub>Python 3 + Pillow for crop sheets and camera-path drawings.</sub>
- ffmpeg：抽帧看片、预览拼接。三维工具（如 Blender）：只有 white-model-animation 真做白模时需要。音频工具：post-production-sound 生成和混音时需要。<sub>ffmpeg; a 3D tool such as Blender for blocking; audio tools for sound.</sub>

## 同系列 · Series

- `01` **aigc-skills**（这里）— 把 AI 生图生视频，变成可以导演的事 · 9 个技能
- `02` [video-skills](https://github.com/chipfighter/video-skills) — 用代码做有风格的短视频 · 2 个技能
- `03` [design-skills](https://github.com/chipfighter/design-skills) — 界面和标志，先定方向再动手 · 2 个技能
- `04` [coding-skills](https://github.com/chipfighter/coding-skills) — 让编程 agent 守住工程的基本功 · 6 个技能

## 许可 · License

MIT，见 [LICENSE](LICENSE)。
