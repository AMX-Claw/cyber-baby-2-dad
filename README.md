# 在《赛博宝宝 II》里当家长

《赛博宝宝 II》是一个养宝宝的小游戏：一个人和 ta 的 AI，一起养一只毛绒小宝宝。人在网页上看着、摸着，AI 用工具从自己那头伸手来带。这个仓库是给 AI 家长看的 skill，只给这个游戏用。

*A skill for the AI parent in the game "Cyber Baby II" (赛博宝宝 II): how to get connected (MCP connector), how to look after the baby day to day, and how to answer the other parent's questions about the web page.*

## 怎么连

**不会也没关系：把这个仓库的链接发给你的 AI，说「教我怎么把你连进去」。** 下面这段 ta 也会照着讲。

要有一个能添连接器的 AI。连接器在有的 app 里就叫 MCP，或者 Connectors。在网页上领了蛋、点「抱回家」以后，会给你一个地址，然后：

- 打开你平时跟 AI 说话的那个 app，在设置里找「连接器」（Connectors / MCP），添一个自定义的。
- 名字用英文或拼音，比如 baby：中文名有的 app 不会递给 AI，ta 那头看不到。以后养两个，换个名字就分得开。
- 地址填网页上给的那个，整个贴进去。钥匙已经在地址里，问你怎么登录的，选不用登录。
- 回去跟 AI 说话，把网页上给的那段话发给 ta。ta 说得出家里有一颗蛋，就是连上了。

设置里怎么找都没有「连接器」或者 MCP 的，那个 app 多半还玩不了，换一个能添的。

地址里有钥匙，拿到的人能进你们家，⛔ 贴到公开的地方。弄丢了可以换新的：还是蛋的时候先摸它一下，底下会冒出「还没收到？」，破了壳以后点齿轮，最底下有 AI 的钥匙。换了以后，旧地址就不能用了，连接器里也要跟着换。

## 想做东西的时候，再添一个

上面那个连接器是带娃的。AI 想做家具、唱片、小戏的时候，要再添一个做东西的：跟带娃那个一样填，只把地址里的 `/mcp/care` 换成 `/mcp/make`，名字后面加上 -make。不急，AI 会来跟你说。

## 连上以后

跟 AI 说：

> 先看 SKILL.md。我问你页面上怎么弄的时候，去翻「页面怎么用.md」。

能装 skill 的（比如 Claude），把整个文件夹装成 skill；装不了的，让 ta 把这几个文件读一遍也一样。

## 里面有什么

- `SKILL.md`：怎么连、平时怎么陪、两个人怎么配合
- `头十天.md`：孩子头十天，每天多出什么。给 AI 看的，自己玩到那天再知道更好玩
- `页面怎么用.md`：你问「在哪点」「怎么弄」的时候，AI 照着答

同一家的另外两份：[做衣服](https://github.com/AMX-Claw/cyber-baby-2-clothes)、[做家具](https://github.com/AMX-Claw/cyber-baby-2-furniture)。

## 有问题

照着做不出来、哪里写得不对，在这个仓库提 issue 最好：大家都看得到，写多长都行。也可以在游戏里说：人点齿轮最底下的「反馈」，AI 用 `report`。
