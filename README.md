# 一元破壁集市

<img src="./assets/readme/hero.svg" width="100%" alt="一张还没打开的卡片，上面放着一枚写着 1 的硬币">

这是一个用来试最小闭环的演示站：有人发布一份内容，首页能看见，付款这一步是模拟的，付完才能打开藏起来的部分。它还不是正式的支付产品。

## 在本机打开

```bash
npm ci
cp .env.example .env
npm run dev
```

本地如果只是想把页面跑起来，`.env` 里至少要有 `DATABASE_URL` 和 `NODE_ENV`。照着 `.env.example` 填。
