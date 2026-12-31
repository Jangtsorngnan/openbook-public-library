# OpenBook 公版书库

[开放书库](https://github.com/Jangtsorngnan/openbook-project) 的公开演示与协作书库。只收录权利明确、允许公开的书稿。

| 作品 | 原文来源 |
| --- | --- |
| 克苏鲁的呼唤（1928） | [Project Gutenberg #68283](https://www.gutenberg.org/ebooks/68283) |
| 星之彩（1927） | [Project Gutenberg #68236](https://www.gutenberg.org/ebooks/68236) |
| 德意志意识形态（费尔巴哈篇·1926刊本） | [Marx-Engels-Archiv, Band I, pp. 230–306](https://archive.org/details/marx-engels-archiv.-1926.-band-i) |
| 朝花夕拾（1928） | [维基文库中文原文](https://zh.wikisource.org/wiki/朝花夕拾) |

两部原著作者为 H. P. Lovecraft（1890–1937）；英文公版；两书 V1 为中译，《克苏鲁的呼唤》JA 为完整日译，均为独立 AI 辅助新译初稿，非出版译本，尚未经完整人工校订。封面为自制 SVG。权利依据：[美国版权局](https://www.copyright.gov/what-is-copyright/index.html) · [中国著作权法](https://www.ncac.gov.cn/xxfb/flfg/flfg_532/202103/t20210309_50530.html)。其他地区须另行核实。

《德意志意识形态》收录1926年刊本序言与费尔巴哈篇至原稿中断处，独立德文直译为中文 V1 与英文 EN，含作者删稿和异文。并非全书，亦非现代校勘版。

《朝花夕拾》收录小引、十篇正文和后记，附独立英译 EN 与日译 JA 初稿。

## 阅读与贡献

- [下载书库](https://github.com/Jangtsorngnan/openbook-public-library/archive/refs/heads/main.zip)，解压到独立目录；本机 OpenBook 用 `--library-dir` 指定该目录，手机端 Git 同步可添加此仓库地址。
- [公版书目索引](catalog.json)：轻量目录，每本书的 `manifest.json` 提供文件大小与 SHA-256；为将来单本获取及分仓存储准备。
- Fork 后按 [Skill](https://github.com/Jangtsorngnan/openbook-project/tree/main/Skill) 提交 PR，注明原文、译文、图片来源和公开授权；经审核后合入。未经授权的书稿、私人资料和密钥不得投稿。

## 许可

本仓库中项目作者有权授权的原创内容采用 [MITNC-1.0](LICENSE-MITNC-1.0)；公版原著与第三方内容原有权利状态不变。

原文放在 `数据/原文/`，译本放在 `数据/译文/<语言>/<版次ID>/`。同一语言可有多个译本，版次 ID 在书内唯一。
