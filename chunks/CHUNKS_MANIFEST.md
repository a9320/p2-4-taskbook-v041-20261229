# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，13339 字节，SHA-256 `59126b8495a742585fdc97eafe713a6990380cf7fc8461dc832ba8f2b35d53b2`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 17788 个字符的 base64 串；`base64.b64decode(...)` 后应为 13339 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `18b064c460ee5110f5fde8fdb724e64649214cf7837e06881eeee380457a18ed` | 6000 | `d06c424a6ebf7a2053679c84d44c21f7643631cd714d06d99a0fade71259f152` |
| `part02.txt` | 8000 | `1edc6f417fe94196fa840bc7a9301ef430846b4ad1d8c035c59a265afce1797d` | 6000 | `7706d69494de03aad1db8c34e355079773d73c7d3b60ed514bef068b29900ea5` |
| `part03.txt` | 1788 | `cb1d6449846c1f2959f72432ee14146cfc4a7eb558fe28cfc8e3705499eddf60` | 1339 | `51a6852a87ae62b7bf67bd571f5d5856193cc859929e131b91ab8f6e79da7307` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "18b064c460ee5110f5fde8fdb724e64649214cf7837e06881eeee380457a18ed", "decoded_bytes": 6000, "decoded_sha256": "d06c424a6ebf7a2053679c84d44c21f7643631cd714d06d99a0fade71259f152"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "1edc6f417fe94196fa840bc7a9301ef430846b4ad1d8c035c59a265afce1797d", "decoded_bytes": 6000, "decoded_sha256": "7706d69494de03aad1db8c34e355079773d73c7d3b60ed514bef068b29900ea5"}, {"part": "part03.txt", "chars": 1788, "text_sha256": "cb1d6449846c1f2959f72432ee14146cfc4a7eb558fe28cfc8e3705499eddf60", "decoded_bytes": 1339, "decoded_sha256": "51a6852a87ae62b7bf67bd571f5d5856193cc859929e131b91ab8f6e79da7307"}]
```

