# OpenBook 公版演示书库

这是 [OpenBook Project](https://github.com/Jangtsorngnan/openbook-project) 的独立公共演示库，只收录核查过可公开使用的作品。不包含私人书库、账户、个人改稿或其他不明权利来源的书稿。

| 书名 | 原著 | 英文底本与出处 |
| --- | --- | --- |
| 克苏鲁的呼唤 | The Call of Cthulhu | [Project Gutenberg #68283](https://www.gutenberg.org/ebooks/68283)，初刊《Weird Tales》，1928 年 2 月 |
| 星之彩 | The Colour Out of Space | [Project Gutenberg #68236](https://www.gutenberg.org/ebooks/68236)，初刊《Amazing Stories》，1927 年 9 月 |

作者：H. P. Lovecraft（1890–1937）。

英文初刊作品已在美国进入公有领域；按[中国著作权法](https://www.ncac.gov.cn/xxfb/flfg/flfg_532/202103/t20210309_50530.html)相关财产权期限，两部原著在中国亦已届满。别处的权利状态可能不同。保留作者署名和作品正文；不收录现代出版社译本、封面或不明版权插图，不使用 Project Gutenberg 标志，不暗示其赞助或关联。[美国版权局说明](https://www.copyright.gov/what-is-copyright/index.html)。

中文 V1 是基于上述英文原文独立生成的 AI 辅助新译初稿，不是现成出版译本；并未完成逐段人工校订。封面为本演示自制 SVG。欢迎按原段号校订，并在投稿时说明来源及公开授权。作品中的历史时代偏见和恐怖描写并不代表本项目立场。

## 使用

下载本仓库 ZIP 或执行：

```sh
git clone https://github.com/Jangtsorngnan/openbook-public-library.git openbook-library
```

把项目文件夹放在 OpenBook 程序旁边，或在本机以 `--library-dir` 指定独立路径。手机端可以在 Git 同步中添加本仓库地址。请勿把个人书稿导出到这份公共副本。书稿格式和 Agent 工作流程见 [Skill](https://github.com/Jangtsorngnan/openbook-project/tree/main/Skill)。

添加作品前须核验原文、译文、插图和其他素材的权利状态；不明或未获准公开的内容不得提交。程序代码的许可证不等于对书稿的授权。

## 书目索引与贡献

[`catalog.json`](catalog.json) 是轻量总目录：每项仅含稳定书目 ID、书名、作者、标签、版次、封面、大小和书源定位。点选某本后再读取它的 `manifest.json`（章节及实际文件的相对路径、大小、SHA-256），不必拉全库。目录定位及清单完整性可核验；下载时固定同一仓库提交，校验清单和每个文件后才发布到本地，失败保留上一版。当前索引和单书清单已生成；客户端选择单本下载尚待接入，现有 Git 同步方式仍可使用。

当书库增大时，公共总目录可以分片，书稿分散至独立的公版仓库或分卷存储，索引记录经过审核的仓库、固定提交和相对路径，不需要把所有文件聚集到同一大仓库，也不自动信任投稿者提供的任意地址。现有两篇示例位于本仓库。

可自由 Fork 本公开仓库并在自己的仓库开发。向公共目录投稿使用 PR，附原作与译文/插图的来源和公开授权；用主程序 Skill 的 `publish_book.py` 导出新目录，只提交原文、所选译本、封面和公开字段。维护者核验权利、格式、重复书籍并刷新索引后合入。不要把未授权稿件、自用认证信息或私人书库推到任何公开仓库。
