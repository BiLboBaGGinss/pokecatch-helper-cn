# Poke'Catch 队伍优化助手（简体中文）

这是 [Poke'Catch Team Optimizer](https://github.com/smuglilgoat/pokecatch-helper) 的简体中文版。它是一个 [Tampermonkey](https://www.tampermonkey.net/) 用户脚本，可以模拟 [Poke'Catch](https://pokecatch-online.app/) 的战斗，从电脑中挑选宝可梦，再通过游戏里的队伍栏位应用推荐队伍。

## 安装

1. 在浏览器里安装 Tampermonkey。
2. 打开 [简体中文用户脚本](https://raw.githubusercontent.com/BiLboBaGGinss/pokecatch-helper-cn/main/pokecatch-team-optimizer.user.js)，确认 Tampermonkey 的安装提示。已安装英文原版时，可先停用原版，再启用中文版。
3. 打开游戏并登录。进入「进度」「队伍/电脑」或对应玩法的选队界面即可使用。

助手默认显示简体中文，宝可梦、招式、剧情道具和地名优先使用游戏自带的简体中文语言包。游戏本体的语言可在游戏设置中切换。

### 从本地安装或调试

在仓库目录运行以下命令：

```powershell
python -m http.server 8765
```

打开 [本地用户脚本](http://localhost:8765/pokecatch-team-optimizer.user.js)，确认 Tampermonkey 的安装提示，再刷新游戏。修改脚本后可重新打开该地址安装新版。Tampermonkey 从中文版 Fork 检查更新。

## 功能

| 游戏界面 | 助手功能 |
| --- | --- |
| 进度 | 查看章节进度、等级上限、可入队数量和数据来源。打开精英战攻略，追踪游走宝可梦、刷取剧情道具或寻找受天气、昼夜、季节影响的特殊宝可梦。 |
| 队伍/电脑 | 模拟章节战斗，查看通关率和团灭位置，将推荐队伍应用到游戏。可为宝可梦中心之间的各路段生成队伍模板，也可清空现有模板。 |
| 冒险 | 快捷切换队伍模板。寻找特殊宝可梦时显示下一次出现时段的倒计时。 |
| 传说及精英战选队 | 推荐满级队伍，计算胜率、捕获率和预计耗时。精英战还可使用顶部的一键优化按钮。 |
| 地下通道选队 | 根据当前主题的守卫宝可梦推荐队伍。 |
| 异色团体战选队 | 根据每回合预期伤害推荐队员和同伴，并估算击败首领所需的回合数。 |
| 电脑列表 | 蓝色标记表示助手推荐，金色表示游戏和助手都推荐。 |

路段队伍按顺序使用前五个模板。准备路段队伍会覆盖对应的模板。清空模板时，脚本会先确认，模板中的宝可梦会返回电脑。

## 自动追踪和刷取

三种追踪功能共用同一个重开间隔，每次重开间隔 10 至 14 秒，每小时最多重开 120 次，达到上限后休息 10 分钟。冒险暂停时脚本会等待，进入活动、传说区域、联盟或对战塔时会停止追踪。特殊宝可梦的出现时段结束后，脚本会恢复此前暂停的道具刷取。

刷新页面会结束助手的追踪任务。如果游戏的章节循环仍在运行，可在进度页面手动关闭。

## 开发和排查

用户脚本是单个 JavaScript 文件，无需构建。提交前可检查语法：

```powershell
node --check pokecatch-team-optimizer.user.js
```

在游戏页面的开发者工具控制台运行 `window.__pcopt.selftest()`，可以执行内置的模拟、存档和界面检查。最近 400 条日志位于 `window.__pcopt.logs`，控制台中的日志前缀为 `[pcopt]`。

发布脚本时需同步更新元数据的 `@version` 和文件顶部的 `VERSION`。

## 署名与许可

原版脚本由 GrumpyOwl 编写。属性克制表来自 [Pokémon Database](https://pokemondb.net/type)，招式和属性可通过 [PokéAPI](https://pokeapi.co/) 交叉核对。项目采用 MIT 许可证，详见 [LICENSE](LICENSE)。
