# 08：一个 defer，为什么也需要工程判断？

## 先看结果

旧 Hero Slider 的 Swiper 外部脚本增加了 `defer`。预期效果是浏览器继续解析页面，不为这段外部脚本暂停 HTML 解析；实际速度改善尚未测量。此次不改轮播配置、CSS 或商品内容。

这是一个一行代码修复，但需要先确认初始化顺序，不能看到“阻塞脚本”就随便加 async。

## 1. 问题是什么？ / Problem

文件：`sections/section-hero-slider.liquid`。

```html
<!-- 修改前 -->
<script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>
```

普通外部经典脚本会暂停解析，等待脚本可用并执行。就像读说明书读到“先去下载附件并看完”，正文阅读暂时停住。浏览器可能已经提前下载部分资源，但这不改变脚本的解析阻塞语义。

Theme Check 将它报告为 `ParserBlockingScript`。该问题存在于旧 section，不能据此认定它正在拖慢当前首页：需要先确认线上页面是否实际使用了该 section。

## 2. 改了什么？ / Change

```html
<!-- 修改后 -->
<script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js" defer></script>
```

`defer` 允许外部脚本下载与 HTML 解析并行，等文档解析完成后执行。它不会减少脚本体积，也不会让下载变成零耗时。

## 3. 为什么不能直接选 async？ / Dependency order

现有初始化逻辑简化后是：

```js
document.addEventListener('DOMContentLoaded', function () {
  new Swiper(/* 现有元素和配置 */);
});
```

这里 `new Swiper` 需要 Swiper 库先存在。`DOMContentLoaded` 会等待 defer 脚本下载并执行，因此当前文档解析流程中顺序为：

```text
HTML 解析 + Swiper 下载
           ↓
HTML 解析结束
           ↓
Swiper 执行，提供 Swiper 构造函数
           ↓
DOMContentLoaded
           ↓
初始化轮播
```

`async` 下载完就尝试执行，DOMContentLoaded 不等待它。如果网络慢，初始化可能先执行，导致 `Swiper is not defined`。

注意：这些结论针对正常页面加载、HTML 解析器插入的外部经典脚本；动态注入 section、主题编辑器重载是另一条生命周期，需要独立检查。本次没有宣称解决那些场景。

参考：[MDN DOMContentLoaded](https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event)、[MDN script](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script)。

## 4. 真实项目里做了哪些保护？ / Professional workflow

- 从干净工作区建立单独分支 `fix/launch-08-defer-slider-script`。
- 修改前备份原文件和全部 Git refs，验证 bundle 可读与 SHA-256。
- 父 PR #13 尚未合并，新 PR 以其分支为 base，只展示这一行修复。先按 #12 → #13 → 本次 PR 的顺序处理；合并后需核对后续 PR 的目标分支。
- 检查所有 `Swiper` 使用点，确认唯一可执行调用在 DOMContentLoaded 回调中。
- 独立审查确认没有新的直接调用或依赖顺序冲突。
- 不顺带重写旧轮播、不关掉检查规则，也不宣称全站已优化。

## 5. 如何验证？ / Validation

| 检查 | 本次实际结果 | 限制 |
|---|---|---|
| `node --test tests/*.test.mjs` | 93 项通过 | 不等于浏览器执行过 Swiper，也不是全部针对本次改动的测试 |
| Theme Check | 3 条 error 降为 2 条，ParserBlockingScript 消失 | 两条 Header ID 提示是已核实的工具误报，工具仍以非零退出 |
| 指定 Liquid 文件验证 | 无 error，有现有 warning | 上游文档 DNS 不可用，使用本机缓存 schema |
| 独立审查 | 无阻塞问题 | 仅静态审查 |
| Shopify 草稿上传、浏览器性能 | 未执行 | 项目负责人要求修复完成后统一检查 |

仍有使用外部 CDN、旧 img_url 等 warning，未在本次改动中扩展处理。不要将“这条错误消失”写成“整个主题零问题”。

## 6. 如何回滚？ / Rollback

撤销本次独立提交，即可恢复原 script 标签。共享分支优先使用对应提交的 `git revert`，随后重新跑测试。只有上传到 Shopify 后，才涉及对草稿或线上资源的同步恢复；本次未上传。

## 7. 术语速查 / Vocabulary

| 英文 | 中文 | 本例含义 |
|---|---|---|
| Parser blocking | 阻塞 HTML 解析 | 解析等待脚本执行 |
| Dependency | 依赖 | 初始化需要先有 Swiper |
| Regression | 回归问题 | 修性能时意外让轮播失效 |
| Static analysis | 静态分析 | 不运行实际购物流程的代码规则检查 |
| Acceptance | 验收 | 在目标主题和场景验证结果 |

## 8. 练习与答案

**预测题：** 把 defer 改成 async，网络很慢时会怎样？

**答案：** DOMContentLoaded 可能在库下载完成前触发，回调执行时 Swiper 不存在。不是每次必然失败，而是出现了与下载时序相关的风险。

**独立练习：** 在单独的本地练习文件中，写一个外部脚本设置 `window.demoReady = true`，在 DOMContentLoaded 回调打印该值。分别比较普通脚本、defer、async。需要浏览器验证时再做，不在生产主题里实验。

**工作表达：** “我先检查依赖顺序，为外部脚本增加 defer，保留现有初始化方式，通过回归测试和静态检查，并记录尚未执行浏览器验收。” 这比只说“我优化了网站性能”更准确。

## 代码与审阅证据

- [本次修复 PR #14](https://github.com/easonmia/Shopify-Project/pull/14)
- [主题修复提交 44e51ea](https://github.com/easonmia/Shopify-Project/commit/44e51ea)
- 提交代码不代表草稿已上传；浏览器验收仍按既定顺序后置。
