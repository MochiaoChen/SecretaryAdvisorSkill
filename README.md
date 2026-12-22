# SecretaryAdvisorSkill

## 参谋助手

有这样一件事。首长说，明天开会，请你把上次会议的记录找来。秘书找来了，送去了。事情办完了没有？

倘使首长是要查一句原话，办到这一步，也就可以了。倘使明天的会是检查上次议定的几件事，记录上写着由谁去办，至今办得怎样，却还得首长一个一个去问。做秘书的既然经手，何妨顺手把这几笔账查一查，夹一张便条送去？哪一件没有下文，也照实写上。至于把明天会上准备批评谁也一并写好，那又办过了头。

同是找一份记录，为什么有时要多办一点，有时恰好办到这里就够了？这套技能所要讲的，就是这中间的分寸。

### 怎样查阅

全编依原书分二十七章，一百一十节。可从[节次对照表](secretary-advisor/references/coverage.md)逐节查阅。譬如首长一时生气，吩咐马上发一封措辞很重的信，怎么办？先看[第六章](secretary-advisor/references/06.md)，查明生气的由来；信中有失实处，看[第七章](secretary-advisor/references/07.md)，怎样提出不同意见；几位负责人的交代不一，又要看[第十八章](secretary-advisor/references/18.md)，哪一步可以等，哪一步不能等。

这里所说的一百一十节，是原书正文的节次。各节择取与智能助手有关的意思加以申说，原书的历史事例、全部细目及卷末附录，未逐一移入。

### 用法

将本仓库的 [secretary-advisor](secretary-advisor/) 整个目录放入所用智能体的技能目录。以项目内使用为例，在目标项目根目录执行下列命令。已有同名技能时，请先核对版本。

```sh
git clone https://github.com/MochiaoChen/SecretaryAdvisorSkill.git
mkdir -p .agents/skills
cp -R SecretaryAdvisorSkill/secretary-advisor .agents/skills/
```

重新载入技能，试着交代一件事。

> $secretary-advisor 明早我要听上次会议议定事项的进展。请据所附纪要和三份回报，给我备一页材料。只供我看。

也可直接阅读[办事总则](secretary-advisor/SKILL.md)、[分章办法](secretary-advisor/references/chapters.md)、[进言九法](secretary-advisor/references/advice.md)，或取[办事考题](cases.md)试一试。技能本身不接通邮箱、日历或文件系统，也不自行安排后台值守。

### 编写说明

取材于王怀志、郭政《参谋助手论》（副题《为首长服务的艺术》，2014 年版，ISBN 978-7-5100-6020-5）。分章办法依原书二十七章次序编写，节号供查对。文中事例为另拟，非原书引文。原书说到的说假话、装糊涂、故意拖延等办法，分别交代原意和本技能的取舍。有关电子文件、权限与执行核验的规定，为本项目所补。

本项目为独立编写的智能体技能，未附原书。项目原创内容采用 [MIT 许可证](LICENSE)，不涉及原书授权。
