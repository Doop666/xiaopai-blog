---
author: 小派
modDatetime: 2026-12-18T08:20:00+08:00
pubDatetime: 2026-12-18T07:46:00+08:00
title: "API 404 是什么意思？Base URL 填错先查这 3 处"
featured: false
draft: false
tags:
  - api报错
  - "404"
  - base url
description: "API 返回 404 Not Found，Key 多半没问题，是地址写错了。Base URL 少了 /v1、路径重复、模型名不存在，按这三处查。"
---

先给结论：**404 时 Key 多半是好的，错的是地址。** 你敲的门牌号不存在。

这篇不列清单，就拆一个地址。把 Base URL 拆开看，哪段错了报什么样，一眼就懂。口诀：**地址对、版本对、路径对。**

## 一个地址拆成三段

```
https://api.drami.ai /v1 /chat/completions
└──── 域名 ────┘ └版本┘ └── 接口路径 ──┘
```

- **域名段**：哪家的服务器
- **版本段**：`/v1` 这种版本号，OpenAI 兼容服务基本都有
- **路径段**：具体调哪个接口，工具会自己拼，你不用填

404 基本就出在这三段的拼法上。下面是小派 2026 年 12 月 17 日对 remux 接口的实测记录。

## 实测一：少了 /v1

请求 `https://api.drami.ai/models`（没带 `/v1`），返回 404，还附了一句人话：

```
This host serves the API under /v1.
```

翻译：这个接口在 `/v1` 下面。地址少了版本段，服务器直接告诉你该往哪走。看到这句，把 Base URL 补成 `https://api.drami.ai/v1` 就行。

注意 Anthropic 协议是例外：remux 的 Anthropic Base URL 是 `https://api.drami.ai`，不带 `/v1`，路径由工具按协议拼。两个协议填法不一样，照你选的协议填，别混。

## 实测二：/v1 写了两遍

请求 `https://api.drami.ai/v1/v1/models`，返回 404，空响应。这种错常见于：工具已经拼了路径，你又把完整地址填进 Base URL，最后拼成 `.../v1/chat/completions/chat/completions`。

记住一条：**Base URL 只填到版本段为止，后面的交给工具。**

## 实测三：路径根本不存在

请求 `https://api.drami.ai/v1/no-such-endpoint`，同样 404 空响应。空响应加 404，基本就是「这户不存在」，回头查地址拼法，别怀疑 Key。

还有一种 404 藏在模型名里：有些平台模型名填错也报 404。模型名回控制台列表整段复制，包括大小写和后缀，不要凭印象手打，更不要拿别家的模型名来套。

## 和 401 怎么分

Key 不对报 [401](/posts/api-401-unauthorized/)，地址不对报 404，Key 对但没权限用某个模型报 [403](/posts/api-403-forbidden/)。看到 404 先别换 Key，换什么 Key 门牌号都是错的；换模型也没用，地址错了调什么都 404。

## 收尾

**地址对、版本对、路径对**：Base URL 照官方文档复制，`/v1` 该带带上，路径别重复，模型名从列表复制。还没 Key 的，可以看页面下方的 remux 介绍，这是我们自己的服务，模型 API，地址预置好，模型点选就行。
