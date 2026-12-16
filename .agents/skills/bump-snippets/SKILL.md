---
name: bump-snippets
description: Use this skill whenever the user requests to update snippets (e.g., "更新代码片段", "同步最新代码片段", "检查代码片段是否需要更新", "check for snippets updates").
---

# 更新代码片段 snippets

根据以下参考信息，检查 `snippets/` 是否需要更新，包括但不限于代码本身和描述文案。若需要，则更新。

1. https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/
2. 组件页面上的外链
3. 描述里的链接

要求：

1. 统一的表达格式，参考现有代码
2. 统一的命名方式，参考现有代码
3. 规范的表达，遵循 https://github.com/ruanyf/document-style-guide
4. 链接页面的内容可能表达不规范、不通顺、不连贯，具体信息可能分散在页面各处，不要照抄，需要整合优化
5. 检查并处理其它不利于阅读和理解的因素

## 检查顺序

1. 打开 uni-ui x 组件列表，确认索引页上的组件（包括同页文档列出的子组件）都有对应片段。
2. 逐个打开描述里的链接。链接返回 301 或 308 说明路径变了，按跳转后的地址更新。
3. 对照组件页的属性和事件表核对 `body` 里的属性名、取值和事件名。属性在模板中使用 kebab-case。
4. 检查新增或废弃组件，同步修改 `snippet` 的 key、`description` 和 README 表格。
5. `description` 只重述组件名的，要改写成一句话说明，依据是该条目的文档页。

## 改完必须跑

```bash
npm run test    # snippets 与 README 的一致性校验
npm run check   # 格式和 lint
```

`npm run test` 会拦截这些问题：描述缺少 `更多信息查看 <链接>。`、同一文件里重复的 prefix、完全相同的 body、README 表格与 snippets 不同步。README 是手工维护的，改 snippet 时同步改对应行。
