# CHUNKS_MANIFEST · givegpt.rar · base64 分块（7 块）

**目标文件**：`givegpt.rar`，36028 字节，SHA-256 `2b5122a0896193541b62f69c2526469677612bcfb56a5793119afadcd8266a2b`。
**拼法**：按 part01 → part07 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 48040 个字符的 base64 串；`base64.b64decode(...)` 后应为 36028 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `7732ab2495811b7c6c7eb2d7ec6fd18a3f099961a2b1ef5637c7b041eb686cd2` | 6000 | `8b686d81b114c8ca1076dfe2d3bb024ec6451fb54d0fb70a3e5c9e29be1923e9` |
| `part02.txt` | 8000 | `53eac605c7e6b4d9a981f1a200236567cc2da3e334445404474005bcda8d6c38` | 6000 | `c6e61cc6ba7dedd28cd0f8d072000ffdb751c5e1181d144724eea175a5d397c2` |
| `part03.txt` | 8000 | `7a6c0f4a55ab27c0ed1fc0a5f280f711f4468539cc0b4843b63f3b7003d15a60` | 6000 | `3457ce89755238c957e0674f95b1e1cfd05259242c2063679f661b8dc2f74b58` |
| `part04.txt` | 8000 | `989d73f4f4f2dd92e524face578a841c66c4a377f6a70680e7551712ab5327c8` | 6000 | `2488386965245a08405098bc9d1067bbf36c2e188e6939bef335b0d27d618a0f` |
| `part05.txt` | 8000 | `e8514803f3796a83868c6f97a7942b755f0645ab391aab3eb7d8aada1731f94d` | 6000 | `89141c897ada0375106b8c8c26fd25aa968514791adb80752a56d0d6ca430cce` |
| `part06.txt` | 8000 | `3096fad8f2aadfc7c3db455996a8ca54fafc0b600a96303db265b1c32dc80a9d` | 6000 | `befff21d514f8e51f8449b00d643c2e567f983eef708a5dca742a61463d7189e` |
| `part07.txt` | 40 | `268c6c5679756b91472fb3529977903b3eff6c7617b2e091f71cb27e78221187` | 28 | `20a685a8e9d70e97f120622671707b230f15c5a28acf2db30078918b01af1031` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "7732ab2495811b7c6c7eb2d7ec6fd18a3f099961a2b1ef5637c7b041eb686cd2", "decoded_bytes": 6000, "decoded_sha256": "8b686d81b114c8ca1076dfe2d3bb024ec6451fb54d0fb70a3e5c9e29be1923e9"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "53eac605c7e6b4d9a981f1a200236567cc2da3e334445404474005bcda8d6c38", "decoded_bytes": 6000, "decoded_sha256": "c6e61cc6ba7dedd28cd0f8d072000ffdb751c5e1181d144724eea175a5d397c2"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "7a6c0f4a55ab27c0ed1fc0a5f280f711f4468539cc0b4843b63f3b7003d15a60", "decoded_bytes": 6000, "decoded_sha256": "3457ce89755238c957e0674f95b1e1cfd05259242c2063679f661b8dc2f74b58"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "989d73f4f4f2dd92e524face578a841c66c4a377f6a70680e7551712ab5327c8", "decoded_bytes": 6000, "decoded_sha256": "2488386965245a08405098bc9d1067bbf36c2e188e6939bef335b0d27d618a0f"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "e8514803f3796a83868c6f97a7942b755f0645ab391aab3eb7d8aada1731f94d", "decoded_bytes": 6000, "decoded_sha256": "89141c897ada0375106b8c8c26fd25aa968514791adb80752a56d0d6ca430cce"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "3096fad8f2aadfc7c3db455996a8ca54fafc0b600a96303db265b1c32dc80a9d", "decoded_bytes": 6000, "decoded_sha256": "befff21d514f8e51f8449b00d643c2e567f983eef708a5dca742a61463d7189e"}, {"part": "part07.txt", "chars": 40, "text_sha256": "268c6c5679756b91472fb3529977903b3eff6c7617b2e091f71cb27e78221187", "decoded_bytes": 28, "decoded_sha256": "20a685a8e9d70e97f120622671707b230f15c5a28acf2db30078918b01af1031"}]
```

