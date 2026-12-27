# Rebase 合并验证

rebase 方式把特性分支的提交重放到基线顶端，历史保持线性，不产生 merge commit。

验证结论：GitHub 的 `merge_method: rebase` 会把 PR 的多个提交逐个重放，并标记为 "rebased"。