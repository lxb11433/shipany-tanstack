# 图制工坊海外版第三轮调研｜品牌、域名和商业场景

2026-12-27 · 美国英语 · [第二轮关键词与页面规划](overseas-tools-seo-round-2.md)

## 优先选择

建议用 **SwapImageText** 作为首轮英文原型的工作名，**PicRetype** 做对照。先验证陌生用户能否看懂“修改图片上已有的字”，再决定注册哪个。首页主标题继续用 **Change Text in an Image**，让品牌和用户任务各自清晰。沿用第二轮的主词数据，change text in image 美国月均 2,400，哥飞 KD 16.1。品牌名包含关键词无法保证排名。

| 候选              | 哥飞美国英语搜索观察                                                           | 取舍                                                                              |
| ----------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| SwapImageText.com | 裸词前三是 PicWish、AILogoCreator、ImageGPT 等改字相关页面，第五条出现换脸工具 | 功能最直观。描述性强，品牌辨识度偏弱，swap 也可能让人想到两段文字互换             |
| PicRetype.com     | 带引号的连写查询返回 0 条，分词查询多是论坛，裸词有不相关结果                  | 较短，便于形成独立品牌。可能被理解成识别图片并重新打字，倒序 RetypePic.com 已注册 |
| RewordPic.com     | 结果涉及图片改字、文本改写和图片重制                                           | 可读性好，但容易被理解为润色，且与直接竞品 ReWords 近似，不优先                   |

建议找 10 位英语用户随机各看一个名称 5 秒，不展示副标题，先让其描述功能，再听名称拼写域名。记录分别有几人说出“修改原有文字”、几人输对网址，以及 OCR、添加文字、文案润色等误解。小样本用于淘汰明显误导的名字，不能预测转化率。

## 域名核对

[哥飞品牌调研](https://seo.web.cafe/chat/c/1571cc8b6d76432e9be12b95fa3e6071) · [40 个域名明细 CSV](https://seo.web.cafe/chat/api/table.csv?id=44cb0cffa489439ba6ff218c3e26be71) · [三个候选的历史检查 CSV](https://seo.web.cafe/chat/api/table.csv?id=ca001bc6089a478fb84c53ed6c8e5a23)

逐条计数修正了哥飞文字总结中的错误。40 个 .com 中，24 个注册局无记录，15 个显示已注册，ImageTextSwap.com 仅有第三方结果。以下均省略 .com 后缀。

- 无记录（24）— GlyphMend、PixelWording、PicWording、RewordPic、RewordPixel、RetypePixel、TextInPic、TextInPixel、PicReletter、ReletterPic、Reletterly、PicRetype、TextOnSnap、PicTextFix、FixPicText、SwapPicText、PicTextSwap、SnapTextFix、PixelReword、TextRefit、WordRetouch、RetouchText、PatchMyPic、SwapImageText。
- 已注册（15）— TypeMend、TextMend、PixelMend、PicMend、WordMend、SnapMend、TextPatch、TypePatch、RetypePic、EditPicText、TypeRefit、TextRetouch、FixImageText、ImageTextFix、LetterPatch。

另查 14 个候选的美国 Google 裸词。RetouchText 有近同名改字应用，GlyphMend 与 PDF 开源项目重合，PatchMyPic 结果指向 Patch My PC，PicWording 和 PixelReword 容易导向猜词游戏。搜索接口没有提供明确的自动纠错标记，只能描述结果倾向。

三个入围域名的主域 Wayback CDX 和 Google site 查询均返回空结果，子域历史检查超时，流量库无可用数据。无法排除历史使用、外链或商标冲突。未做正式商标检索。根据 [Porkbun 的 .com 公开价格](https://porkbun.com/products/domains/com)，普通非溢价一年注册和续费均按 11.81 美元参考。候选域名是否可买、是否溢价及实时价格仍以注册商为准。

## 24 个场景词中哪些适合做产品

[哥飞商业场景对话](https://seo.web.cafe/chat/c/85c1229a7d2e4aa7b68d223c3b1d12e2) · [24 词规划师 CSV](https://seo.web.cafe/chat/api/table.csv?id=d5969a50c708407381608dcad48a88aa) · [8 词前三条自然结果 CSV](https://seo.web.cafe/chat/api/table.csv?id=4faf7fdb5e124c229311d06d6eca95a1)

Google Ads 规划师美国英语口径截至 2026 年 11 月。24 个词中有 9 个返回月均量，15 个未收录。未收录不能按零处理。搜索结果分类根据哥飞返回的标题、摘要和路径，未验证竞品编辑效果或付费率。

| 搜索词                | 月均 | 11 月 | 哥飞 KD | 处理建议                                                                                    |
| --------------------- | ---: | ----: | ------: | ------------------------------------------------------------------------------------------- |
| match font from image |  720 |   480 |    18.3 | 主要找字体。能输出字体匹配结果后再考虑单独做                                                |
| flyer editor          |  320 |   210 |       — | 前三都是制作新传单，暂不主攻                                                                |
| menu editor           |   90 |    70 |       — | Canva、Adobe 提供新建，[Editor.menu](https://editor.menu/) 支持上传菜单，适合测试旧菜单改价 |
| edit text in canva    |   50 |    30 |      41 | 品牌教程意图                                                                                |
| fix ai text           |   40 |    40 |    36.6 | 主要是润色 AI 写作，避开                                                                    |
| logo text editor      |   20 |    20 |    58.1 | 模板创作意图较强                                                                            |
| change logo text      |   10 |    10 |    39.2 | 含改旧图意图，先做案例                                                                      |
| edit text in logo     |   10 |     0 |       — | 暂不拆页                                                                                    |
| edit menu online      |   10 |     0 |       — | 与菜单案例合并                                                                              |

### 未收录但值得做样图的需求

| 场景           | 美国搜索样本                                                                                                                          | 用什么验证                                                           |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| 修改价格       | change price in image 首位为 [ReWords 改价页](https://rewords.ai/edit-price-in-image/)，change price on menu 却多为 POS 教程和讨论    | 一张菜单同时改三处，核对小数点、货币符号、对齐和其他菜品是否保持不变 |
| 修复 AI 图错字 | fix text in ai image 首位为 [EditTextImage 修字页](https://edittextimage.com/fix-text-in-ai-generated-image)，和 fix ai text 意图不同 | 用现有海报样例改错拼，展示纹理背景及文字边缘放大对比                 |
| 商品图改文案   | edit text on product photo 前两位为 Canva、Fotor 通用页，第 3 为 [商品图专页](https://edittextimage.com/edit-text-in-product-photo)   | 核对包装、商品轮廓和其他品牌元素是否发生变化                         |
| 多图批量替换   | replace text in multiple images 前三为两家通用工具和一个论坛求助帖                                                                    | 先记有多少用户连续多张改相同文案。多图批量和单图多框是两项不同能力   |

其余 10 个未收录词为 edit text in menu、edit text on flyer、edit text on invitation、change text on product image、correct spelling in image、edit text in image without photoshop、change font in image、batch edit text in images、change date on invitation、edit text on banner。
其中 change date on invitation 首条为婚礼改期卡商品，优先级低。

## 首版决策

保留改字首页、去字工具页、截图改字页的原有顺序。首页用菜单改价、AI 海报纠错和商品图三组示例代替大量近似落地页。先看每组上传后成功下载率、二次编辑率、付费率与每次成功交付成本，再决定单独建页。没有证据支持用广告出价推算用户愿付价格或 80% 毛利。

本轮仅做调研。未注册域名、创建站点、修改产品代码或部署。
