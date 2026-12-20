# 课程页怎么更新

页面路径是 `/class.html`。合并进网站分支之后，地址是：

https://www.wangyazhou.com/class.html

这页不进全站导航，带 `noindex`。它和成绩页互相链接，不和写作站的文章导航混在一起。

上课和缴费写在 `_data/classes.yml`。Jekyll 构建时把这份数据注入页面。改完 YAML 需要发布，页面才会更新。

这份说明在 `docs/` 里。Jekyll 排除了整个 `docs` 目录，所以它不会变成网站上的一篇文章。

## 谁改什么

新增一节课或一笔缴费，在 `_data/classes.yml` 里追加一条，然后发布。

Bo 改版式、配色，或补上还没写进 YAML 的记录时，才需要动页面代码。

不要往仓库里放密码、令牌、cookie 或私钥。

## YAML 里写什么

每门课一条。`key` 只用 `spanish` 或 `boxing`。上课写在 `sessions`，缴费写在 `payments`。

上课至少写 `date`，格式 `"YYYY-MM-DD"`，要加引号。`credits` 空着就是 1，连上两节或这次扣了不止一节才写。`mode` 只用 `线上` 或 `线下`，空着按线下。`note` 可选。

缴费的 `date`、`amount`、`credits` 都要填。金额和课时写数字，不要写进备注里代替数字。

页面自己算：剩余课时 = 全部已购减全部已上。本卡已上 = 最近一次缴费日期之后的课时（缴费当天不算）/ 该次购买的课时。拳击最近一次缴费是 12/20，当天上课不算进新卡，所以本卡是 0/10，剩余 10 节。不要在 YAML 里另写一个余额。

颜色按 `key` 写在 `class.html` 的 `--course-spanish` 和 `--course-boxing` 里。YAML 里的文字不能改页面颜色，也不能写成 HTML。

## 检查

在仓库根目录执行：

```bash
node tests/classes.cjs
```

测试对照 `_data/classes.yml` 里的购课、已上和剩余。页面脚本必须注入 `site.data.classes`。
