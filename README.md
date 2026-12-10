# 商用空调wifi项目 云云对接 · OAuth 授权回调页

## 这个仓库是干什么的

接收云端开放平台 OAuth 授权完成后的浏览器跳转，
从 URL 里取出 `code` 并显示出来，供手工复制去兑换 accessToken。

## 为什么需要它

云端平台要求回调地址必须"完整、可外网访问"，`http://127.0.0.1` 不满足要求。
本页面是纯静态页，不需要后端，托管在 GitHub Pages 就能得到一个公网 HTTPS 地址。

## 关联项目

| 项目 | 内容 |
|---|---|
| 项目 | 泰国 B端客户 / 便利店等 空调云云对接 |
| 应用 | 商用空调 |
| SystemID | SV-********-0000 |
| 平台 | 企业云端开放平台（openservice.haigeek.com） |

## 回调地址
https://bennettsky.github.io/oauth-cb/
