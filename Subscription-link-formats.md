## 订阅 链接 和 json 文本 格式

### anytls

`curl https://7.1.2.7:943/sub/7f5238cdf9f23c15/anytls | jq`

```json
{
  "version": 1,
  "servers": [
    {
      "url": "anytls://g4c...#a6",
      "type": "anytls"
    }
  ],
  "bytes_used": 423892948328,
  "bytes_remaining": 4941723795218
}
```

### overtls

`curl https://7.1.2.7:943/sub/7f5238cdf9f23c15/overtls | jq`

```json
{
  "version": 1,
  "servers": [
    {
      "url": "ssr://NjYuMTEyLjIwOS4xMDc6N...",
      "type": "overtls"
    },
    {
      "url": "ssr://OTcuNjQuMTcuMTg0Ojc2...",
      "type": "overtls"
    }
  ],
  "bytes_used": 423892953809,
  "bytes_remaining": 4941723789737
}
```
