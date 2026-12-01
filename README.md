# 海报设计 · haibaosheji

一个面向中文海报设计的 Codex Skill。给它一句话简报，或者上传一张参考海报并提供新主题和文案，它会调用 Codex 的生图能力完成画面和排版。适合演出、展览、活动宣传、社交媒体封面等场景。

[查看技能源文件](SKILL.md) · [下载发行版](https://github.com/thinhlam9733-afk/haibaosheji/releases/latest) · [参与讨论](https://github.com/thinhlam9733-afk/haibaosheji/discussions)

## 作品展示

| <a href="examples/01-type-in-formation.png"><img src="examples/01-type-in-formation.png" alt="《字阵》海报" width="230"></a><br><strong>《字阵》</strong><br>无参考图 · 实验字图构成 | <a href="examples/02-night-broadcast.png"><img src="examples/02-night-broadcast.png" alt="《夜航电台》海报" width="230"></a><br><strong>《夜航电台》</strong><br>无参考图 · 双色专色叠印 |
| :---: | :---: |
| <a href="examples/03-silent-tide.png"><img src="examples/03-silent-tide.png" alt="《静潮》海报" width="230"></a><br><strong>《静潮》</strong><br>无参考图 · 纸面压印与视觉隐喻 | <a href="examples/04-paper-city.png"><img src="examples/04-paper-city.png" alt="《纸上造城》海报" width="230"></a><br><strong>《纸上造城》</strong><br>单图参考 · 继承版式与材质 |

《纸上造城》以《夜航电台》为参考，沿用两色油墨、纸张颗粒和斜向构图，把唱片波纹换成折纸形成的城市轮廓。活动主题、日期和地点均为示例。

[查看四张海报的完整生成提示词](examples/PROMPTS.md)

## 两种用法

| 你提供什么 | 技能怎么用 |
| --- | --- |
| 主题或简报，可附标题、日期、场地和画幅 | 根据主题选择视觉方向，设计主视觉、文字层级和构图，再生成整张海报 |
| 一张参考海报、新主题和新文案 | 分析参考的构图、文字层级、光影和材质，用新的主视觉和文案完成设计 |

技能内置八种设计方向，包括实验字体、极简物象、视觉隐喻、瑞士网格、电影感摄影和网版印刷。出图后会检查主体辨识度、文字、构图与质感。

## 安装到 Codex

1. 从[发行版页面](https://github.com/thinhlam9733-afk/haibaosheji/releases/latest)的 **Assets** 下载 `haibaosheji.zip` 并解压。
2. 将解压出的整个 `haibaosheji` 文件夹放到个人技能目录 `~/.agents/skills/`，或放到当前项目的 `.agents/skills/`。安装后，文件路径应为 `haibaosheji/SKILL.md`。
3. 在有生图能力的 Codex 会话里输入 `$haibaosheji` 并描述任务。如果技能没有显示，请重启 Codex。

也可以直接查看[技能源文件](SKILL.md)，并把它保存为上述路径中的 `SKILL.md`。技能本身是单文件，生成图像需要 Codex 中可用的生图工具。

## 可以直接试的指令

**从一句话开始**

> $haibaosheji 为「夜航电台」做一张 2:3 竖版独立音乐演出海报。主标题「夜航电台」，时间「12 月 20 日 20:00」，地点「重庆」。用丝网印刷质感，保留足够留白。

**从一张参考图开始**

> $haibaosheji 根据我上传的参考图，为摄影展「城市边角」做一张竖版海报。参考图的留白和字阶可以沿用，主视觉换成雨后城市的倒影，画面文字使用我提供的展览信息。

系列物料或者需要准确中文文案的场合，建议在发布前核对标题、日期和地点。

## 反馈

欢迎在 [Discussions](https://github.com/thinhlam9733-afk/haibaosheji/discussions) 分享试用结果和改进想法。安装或运行遇到可复现的问题，可以在 [Issues](https://github.com/thinhlam9733-afk/haibaosheji/issues) 提供使用环境、操作步骤和报错信息。
