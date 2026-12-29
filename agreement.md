[← qqqlsm666](https://github.com/qqqlsm666)　 /　 [English](#english)　 ·　 [中文](#中文)

# Three agents, one source

![Three agents cite three articles based on a single experiment.](./evidence.svg)

## 中文

### 第四个智能体该去找什么？

假设你问三个智能体，某个模型在一项测试上的准确率是多少。它们都回答 **90%**，还各自附了一条链接。下面的数字和资料都是虚构的。

| 智能体 | 找到的资料 | 90% 从何而来 |
| :--- | :--- | :--- |
| A | 论文 | 论文表 2 记录了 100 道题的测试结果，其中 90 道答对 |
| B | 技术博客 | 作者把表 2 画成了柱状图 |
| C | 排行榜 | 维护者从博客的柱状图里摘录了这个分数 |

我会先问，究竟想核实哪件事？

如果关心的是**论文有没有算对**，我希望第四个智能体找到逐题预测和评分规则。假如它重新计分，发现有一道空答案被误判为正确，分数就会从 90% 变成 89%。原来的三条链接依然彼此吻合。

如果关心的是**换一批题还能不能答对九成**，重新计分就答不了这个问题。我想看同一模型按相同规则，在从目标任务中独立抽取的新题上表现如何。

这也改变了我看检索结果的方式。除了保存网页地址，我还想为每个数字留一条来路，标明它来自哪次测量、经过谁的转述，以及哪一步可以重新核算。

## English

### What should the fourth agent look for?

Suppose three agents report **90% accuracy** for a model on a benchmark. Each supplies a different link. The numbers and sources in this example are fictional.

| Agent | Source | Where the score came from |
| :--- | :--- | :--- |
| A | Paper | Table 2 reports 90 correct answers out of 100 |
| B | Blog post | The author plotted the results from Table 2 |
| C | Leaderboard | A maintainer copied the score from the plot |

I’d give the fourth agent a different assignment depending on the claim.

**Was the score calculated correctly?** Find the individual predictions and the scoring rules. Suppose a blank answer was mistakenly marked correct. Rescoring would bring the result down to 89%, even as all three links continued to agree.

**Will the model do as well on new questions?** Rescoring the same answers can’t tell us. I’d look for an evaluation of the same model under the same rules on a fresh, independently drawn sample from the target task.

That distinction changes what I want a retrieval system to keep. Alongside each URL, I’d like a trail for each number. Who measured it, who repeated it, and which step can we check again?
