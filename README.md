# mbti-kb

MBTI 16 型人格测试应用的在线知识库（联网校验更新源）。

- `version.json`：版本清单（version / updatedAt / parts / sha256）
- `kb/p01.txt` … `kb/p20.txt`：gzip + Base64 编码的知识库分片，按顺序拼接后解码即为 `knowledge.json`
- 数据来源：Myers & Briggs Foundation、The Myers-Briggs Company、16Personalities、科普中国、澎湃新闻、Stein & Swan (2019) 等公开资料整理。
- 应用在联网时会读取版本清单；发现新版本后拉取分片、解码、做结构与一致性校验，通过后才替换本地知识库；校验失败或断网时自动使用内置的已验证版本与本地缓存。
