# 历次修改学习索引

以下是已有 PR 的简要导读，不是每项完整的事后复盘。查看 PR 获取真实差异；合并与部署状态需实时核对。

| 案例 | 问题与改法 | 学习重点 | 代码证据 |
|---|---|---|---|
| 01 CSS 引用 | 删除浏览器 CSS 中无效的 SCSS 引用 | 构建源码与浏览器资源的区别 | [PR #7](https://github.com/easonmia/Shopify-Project/pull/7) |
| 02 首图加载 | 根据 section 所在位置设置图片加载优先级 | 首屏图片与后续图片不能一律 lazy | [PR #8](https://github.com/easonmia/Shopify-Project/pull/8) |
| 03 图片 alt | 缺少描述时明确传空字符串，保留已有描述 | 空 alt 不等于写好了有意义的商品说明 | [PR #9](https://github.com/easonmia/Shopify-Project/pull/9) |
| 04 可访问名称 | Logo、热点增加名称，避免空链接 | Accessible name 影响读屏理解；不代表完整无障碍达标 | [PR #10](https://github.com/easonmia/Shopify-Project/pull/10) |
| 05 标签结构 | 修复额外结束标签与条件分支缺少起始标签 | 浏览器能容错不代表 HTML 正确；空配置也要测 | [PR #11](https://github.com/easonmia/Shopify-Project/pull/11) |
| 06 缺失 CSS | 删除指向不存在资源的引用，保留内联 CSS | 不能为了消除错误创建无用的空文件 | [PR #12](https://github.com/easonmia/Shopify-Project/pull/12) |
| 07 图片尺寸 | 使用图片对象的真实宽高补充属性 | 固有尺寸 / intrinsic dimensions 与 CSS 显示尺寸不同 | [PR #13](https://github.com/easonmia/Shopify-Project/pull/13) |
| 08 脚本加载 | 给外部 Swiper 加 defer | 下载与执行的区别、DOMContentLoaded 依赖顺序 | [完整案例](08-defer-slider-script.md) |

## 小练习

- 为什么删除一个空链接比给它随便填文字更合适？
- 为什么把三个 Header block ID 改成不同值可能引入设置回归？
- 图片有 CSS 宽高时，为什么仍可能需要 HTML width/height？不要推断本案例必然降低了 CLS，要看实际布局测量。

## 后续案例

- [09：文字对比度、默认配色回归测试与验证边界](09-teaser-contrast.md)
- [10：开发商店支付诊断与纠正错误假设](10-development-store-payment-diagnosis.md)
