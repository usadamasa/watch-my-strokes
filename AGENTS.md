# AGENTS.md

## PR のラベル

- PR の本文に、閉じる issue を `Closes #N` で 1 行ずつ書く。pr-labels workflow が issue の種類のラベルを PR へ写す。
- issue を閉じない PR は、`gh pr create --label` で種類のラベルを付けて作る。選び方は `github-ops:labeling-github-issues` skill。
