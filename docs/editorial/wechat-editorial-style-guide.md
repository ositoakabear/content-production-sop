# WeChat Editorial Style Guide for 势差

This guide applies to paste-ready WeChat articles published under the public account "势差".

## 1. Brand Positioning

"势差" should feel like a calm editorial notebook for products, brands, new consumption, startups, AI, and cross-border business. The visual language should be analytical, restrained, and slightly sharp: warm paper background, black structural shapes, and one small red accent.

Avoid a marketing-poster look. Do not use loud gradients, busy decorative graphics, or stock-style atmosphere images when the article is an analysis or product observation.

## 2. Opening Banner

Use a branded opening banner at the top when the article is packaged as a finished WeChat post.

Default universal banner asset:

```text
/Users/axiong/Desktop/文档集合/公众号/头像/shicha_editorial_banner.gif
```

Current product-local copy:

```text
/Users/axiong/Desktop/文档集合/公众号/Kickstarter/Poplight/00_shicha_editorial_banner.gif
```

Recommended banner specs:

- Size: `1080 x 300`
- Format: GIF preferred; static PNG is acceptable when GIF upload or preview fails
- Visual basis: use the "势差" avatar language, with off-white paper, black rising geometric planes, and a small red differential mark
- Content language: keep only the logo, `势差`, and one cross-column slogan
- Default slogan: `看见新商业背后的结构势能`
- Placement: first visual inside the article body, before the opening paragraph
- Do not add an additional in-body title card after the banner by default. The WeChat title and cover already carry the headline, and repeating it makes the first screen heavy. If a project intentionally keeps an in-article H1, it must differ from the external title.
- Styling in HTML:

```html
<section style="margin:0 0 22px;text-align:center;">
  <img src="..." alt="势差公众号通用动图 banner" style="display:block;width:100%;height:auto;" />
</section>
```

## 3. Article Title Cover

Use only two text levels on a standard article title cover:

1. The column label
2. The subject or product name

Do not add a slogan, core selling point, feature phrase, emotional hook, campaign result, or a duplicate of the article headline. The article title and digest carry the click-through proposition; the cover should prioritize brand recognition, product recognition, and reliable cropping.

For the Kickstarter product-observation column, the fixed column label is `本周好物观察`, followed only by the official product name. Preserve the product's official capitalization when it is in English.

## 4. Article Ending And “关注势差” Conversion Module

Every finished article must keep the ending modules in this order:

1. Final personal commentary or article conclusion
2. The `关注「势差」` conversion copy
3. The platform-native official-account profile card
4. Optional book or product recommendation cards when the article has an approved commerce plan
5. References, each with the source title followed by its full plain-text URL on the next line. Keep notes separate. Follow [the general writing standard, section 9](wechat-general-writing-skill.md#9-公众号参考资料的标题和完整网址).

Placement rules:

- Insert the conversion module immediately after the final judgment. Do not interrupt the article's reasoning with it.
- Keep the profile card before `资料参考`, `资料来源`, `资料口径`, `延伸阅读`, or `LINKS`; source material remains the final evidence module.
- Do not number the conversion module as another article section by default. It is an ending action module, not part of the argument.
- Use exactly one platform-native WeChat profile card. Do not imitate the card with an HTML screenshot, generated image, QR-code banner, or a hand-built fake card unless the owner explicitly requests a fallback.
- Any editing placeholder such as `请在这里插入公众号名片` must be removed before publication.

Copy standard:

- Keep exactly two visible paragraphs before the profile card, using the fixed copy below. Do not add an eyebrow, article-specific bridge, product-specific sentence, second account description, slogan, article count, follower count, or platform metadata.
- First paragraph: `关注「势差」`
- Second paragraph: `我们持续观察技术与需求如何重塑商业：从新产品到独角兽，从行业变化到 AI 时代，不只看发生了什么，也看变化为何发生、将走向哪里。`
- Treat this wording as account-level fixed copy across Kickstarter, unicorn, industry, and AI articles. Do not adapt it to the current subject unless the owner explicitly supplies replacement copy.

Default formatting:

- Container: `margin:40px 8px 30px; padding:22px 20px 20px; background:#f7f4f0; border-top:4px solid #111111;`
- Heading: `16px`, black bold; fixed text `关注「势差」`
- Body: canonical `14px / 2em / 0.045em`
- Card insertion note during editing: place a `12px` neutral-gray centered note immediately after the conversion container; replace the note with the native card and remove the note before publication
- Do not add red sidebars, oversized display type, multiple background colors, or a second promotional card around the native profile card.

Default HTML copy block:

```html
<section style="margin:40px 8px 30px;padding:22px 20px 20px;background:#f7f4f0;border-top:4px solid #111111;">
  <p style="margin:0 8px 14px;color:#111111;font-size:16px;line-height:1.55em;letter-spacing:0.02em;font-weight:700;">关注「势差」</p>
  <p style="margin:0 8px;color:rgba(0,0,0,0.9);font-size:14px;line-height:2em;letter-spacing:0.045em;">我们持续观察技术与需求如何重塑商业：从新产品到独角兽，从行业变化到 AI 时代，不只看发生了什么，也看变化为何发生、将走向哪里。</p>
</section>
<!-- 紧接上方模块插入平台原生「势差」公众号名片；不要把名片做进自制卡片，插入后删除编辑提示。 -->
```

## 5. Mini-Program Entry

Do not add a mini-program entry until the account has a confirmed mini-program appid, landing path, and entry image.

When available, add a picture-style mini-program entry after the opening banner or in the bottom conversion area. Use the WeChat image mini-program format rather than a plain text link.

Required fields to collect before implementation:

- Mini-program appid
- Landing path
- Display nickname
- Entry image
- Whether the entry is for a product, report, resource pack, or account service

## 6. Body Typography

Use the following default hierarchy for finished WeChat posts. It was calibrated from the final published Sakana AI article package and is the canonical baseline for future articles.

| Text role | Default size |
| --- | ---: |
| Series label / eyebrow | `13px` |
| In-article H1 | `17px` |
| Numbered section H2 | `16px` |
| Body paragraphs, cards, quote boxes, and data values | `14px` |
| Image captions, image-source lines, small data labels, and source notes | `12px` |

Shared body styling:

- Body font size: `14px`
- Body line-height: `2em`
- Body letter-spacing: `0.045em`
- Body color: `rgba(0, 0, 0, 0.9)`
- Paragraph side margin: usually `0 8px`
- Caption and source-note color: `rgb(136, 136, 136)` or a nearby neutral gray

Implementation rules:

- Apply the new value to every explicit `font-size` declaration for that text role, including nested `span`, `strong`, and other inline elements. A parent font size does not override a stale inline value after content is pasted into the WeChat editor.
- Treat `13px / 17px / 16px / 14px / 12px` as one hierarchy: series label, optional H1, H2, body, and caption/source note.
- Cards, quote boxes, highlighted conclusions, and table values follow the `14px` body size unless they are explicitly classified as a small label or source note.
- Image captions, image sources, footnotes, data-source notes, and reference lists use `12px`.
- Project-specific playbooks inherit this hierarchy unless they document an intentional local exception.
- A looser or denser rhythm is allowed when the article type needs it, but the default reusable template starts from `14px / 2em / 0.045em`.

## 7. Emphasis Rules

Use emphasis to improve scanability, not to decorate every paragraph.

Recommended emphasis layers:

- Black bold: core judgment or sentence-level conclusion
- Brand-red text without bold: important data, pricing, growth result, strategic move, or business insight
- Green dashed underline on regular black text: hard facts such as price ranges, product parameters, category expansion, dates, and named mechanisms
- Gray regular text: captions, source notes, secondary labels, and image-source lines
- Black bold: author line, copyright note, field label, and source label when a label needs emphasis

Default brand red:

```text
#b51e12
rgb(181, 30, 18)
```

Default dashed-underline green:

```text
#3aaa35
rgb(58, 170, 53)
```

Example inline styles:

```html
<span style="font-weight:bold;">核心判断</span>
<span style="color:#b51e12;">关键数据或商业结论</span>
<span style="text-decoration:none;border-bottom:2px dashed #3aaa35;padding-bottom:1px;">价格、参数、品类或硬信息</span>
<span style="color:rgb(136,136,136);">图注、资料口径或辅助信息</span>
<span style="font-weight:bold;">图源：</span>
```

Rules of thumb:

- One paragraph should usually have at most one emphasized phrase.
- Treat black bold, colored text, and the green dashed underline as three mutually exclusive emphasis methods. A phrase may use exactly one of them, never two or three.
- This mutual-exclusion rule has no conversion-module exception. Do not combine red text with bold, dashed underline with bold, colored text with dashed underline, or all three together.
- Check inherited styles as well as the phrase's own inline style. If a bold or colored parent would leak into an underlined child, split the sentence into sibling spans or remove the parent emphasis.
- Use black bold for the content that a reader should remember after skimming.
- Use brand-red regular text for the small number of data or risk signals that require color.
- Use the green dashed underline for precise facts, not broad opinions. Keep the text itself black unless another rule explicitly changes its color.
- Do not use the browser-native solid underline (`text-decoration:underline`) for editorial emphasis. Use the inline `border-bottom` declaration above so the dashed style survives rich-text copying more reliably.

## 8. Founder And Team Visual Evidence

When an article uses a founder, creator, executive, or development team as part of its argument, the team section must include at least one identifiable, real image of that person or team. A product render, stock office image, AI-generated portrait, or anonymous conference crowd does not count as team evidence.

- Prefer, in order: an official team photo or creator portrait; a photo from the brand's own story/interview page; a reputable media or event portrait; a verified company-profile photo.
- Save the final asset in the product folder with a semantic filename such as `05_<product>_founder_<name>.jpg` or `05_<product>_team.jpg`.
- Every caption must identify the person/team, role, source, and—when an older historical photo is used—the time or original context. Do not present an old employer-era photo as a current startup team photo.
- If no credible founder/team image can be found, state that limitation in the research notes and do not fill the slot with an unrelated visual. The article may use a verified early product, workshop, or company-story image instead, but the caption must say what it is.

This rule applies across product observations, company profiles, and founder-led analysis. It exists to make team credibility visible and auditable, rather than decorative.

## 9. Article-Type Notes

For Kickstarter product observations:

- Use the universal `势差` banner. Do not add a Kickstarter-specific series label inside the GIF.
- Keep the article grounded in user pain points, product mechanism, campaign credibility, risk, and fit/non-fit audience.
- Add business-model or go-to-market analysis when the product has meaningful pricing, channel, DTC, creator, or crowdfunding signals.

For unicorn or company case studies:

- Use the universal `势差` banner. Do not add a unicorn-specific series label inside the GIF.
- Use either black bold or brand-red regular text for valuation, revenue, profitability, financing, and strategic turning points; never combine the two on the same phrase.
- Keep founder, investor, monetization, and competitor sections visually scannable.

For AI or thinking essays:

- Banner language should stay quieter.
- Use fewer cards and fewer colored highlights.
- Let paragraph rhythm and section titles carry the argument.

## 10. 富文本页面开头的绿色虚线样例

补充日期：2026-09-25，作者明确要求；适用于各栏目富文本复制页。

- 在富文本页面开头的编辑工具区提供一个可单独复制的绿色下划虚线文字样例，便于作者将样式应用到正文。
- 样例放在正文复制区（如 `#copy-root`）之外，不进入“复制全文”内容、纯正文文件或最终发布正文。
- 样例文字为“绿色虚线下划线样例”，使用黑色常规字重，绿色仅用于下边框：`border-bottom:2px dashed #3aaa35;padding-bottom:1px;`。不要叠加加粗、绿色字色或浏览器原生实线下划线。
- 提供“复制样例”按钮，复制时保留内联样式；剪贴板权限受限时自动选中样例，提示用户手动复制。
- 样例是编辑辅助，不是图片；作者可复制到编辑器后替换文字，再用于正文需要强调的位置。
- 此项为作者指定的编辑辅助入口，沿用本文件的绿色虚线强调样式；不因此批量替换其他正文样式。

```html
<span style="font-size:14px;line-height:2em;letter-spacing:0.045em;color:#111111;font-weight:400;text-decoration:none;border-bottom:2px dashed #3aaa35;padding-bottom:1px;">绿色虚线下划线样例</span>
```
