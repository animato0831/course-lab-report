# 课程实验报告 Codex Skills

用 Codex 根据课程资料写预习报告、整理实测数据、生成 Word 和 Excel，或按老师批注修订已有报告。

## 选哪个 Skill

| Skill | 用途 |
| --- | --- |
| [course-lab-report](SKILL.md) | 通用版。负责整理资料、写报告、制作表格和图表，适用于不同课程。 |
| [course-lab-report-physics-npu](course-lab-report-physics-npu/SKILL.md) | 西工大大学物理实验补充。提供报告栏目、有效数字和不确定度处理规则。 |
| [course-lab-report-electrical-and-electronic-technology-npu](course-lab-report-electrical-and-electronic-technology-npu/SKILL.md) | 西工大电工电子技术实验补充。提供报告范例、接线图、测量表、相量和曲线检查要点。 |

写西工大这两门课的报告时，可同时调用通用版和对应课程补充版。具体栏目与计算要求以本次实验资料为准。

## 安装到 Codex

1. 在 GitHub 仓库页面选择 **Code → Download ZIP**，下载并解压。
2. 打开用户目录下的 `.agents/skills/`，没有这个目录就新建。Windows 可在资源管理器地址栏输入 `%USERPROFILE%\.agents\skills`，macOS 和 Linux 的路径是 `~/.agents/skills/`。
3. 安装通用版时，在该目录下新建 `course-lab-report`，把解压后的仓库根目录里的 `SKILL.md` 和 `references/` 复制进去。安装课程补充版时，把所需的课程文件夹整个复制到 `.agents/skills/`，保留内部结构。
4. 在 Codex 输入 `$` 并选择对应 Skill。若列表未显示新 Skill，重启 Codex 后再试。

[Codex 官方 Skill 文档](https://learn.chatgpt.com/docs/build-skills)

## 怎么用

把材料上传到对话，或放到当前工作区。告诉 Codex 实验名称，以及要做**预习报告、完整报告还是修订**。

| 要做什么 | 建议提供的材料 | 主要输出 |
| --- | --- | --- |
| 预习报告 | 讲义、教材或课件，空白报告、范例或老师要求（如有）。 | Word 预习报告。需要现场记录的实验会配可编辑的 Excel 空表。 |
| 完整报告 | 预习阶段的资料，加上实测读数、测量条件、仪器参数，以及有用的板书或课件照片。 | Word 完整报告。需要数据处理或作图时，附含原始读数、公式和图表的 Excel。 |
| 修订报告 | 需要修改的 Word、配套 Excel，以及老师批注、新数据或具体修改要求。 | 更新指定文件，并核对受影响的结果和图表。 |

现场记录可以是照片，也可以把多张照片合成一个 PDF。电路图、光路图或装置示意图按任务需要制作，可另存 JPG 并放进 Word。读数不清或关键参数缺失时，Codex 会指出待核对的项目。

例如，把大物讲义和空白报告放进工作区后，可以这样说：

```text
用 $course-lab-report 和 $course-lab-report-physics-npu，按空白报告完成这次大学物理实验的预习报告，并准备现场记录用的 Excel 表。
```

## 许可证

[MIT](LICENSE)
