---
title: 游戏与实验
description: 一些在浏览器里直接运行的小游戏
---

# 游戏与实验

拍照之余，做点好玩的。这里放了一些用 HTML / CSS / JavaScript 写的小游戏，全部在浏览器里运行，不需要安装任何东西。

<div class="grid cards lab-cards" markdown>

-   <span class="lab-emoji">🔢</span> **2048**

    ---

    移动并合并相同数字，目标拼出 2048。

    [:octicons-arrow-right-24: 开始游戏](2048.md)

-   <span class="lab-emoji">🐍</span> **贪吃蛇**

    ---

    经典贪吃蛇，吃到果实会变长、加速。

    [:octicons-arrow-right-24: 开始游戏](snake.md)

-   <span class="lab-emoji">🦜</span> **记忆翻牌**

    ---

    翻开卡片，把相同图案两两配对。

    [:octicons-arrow-right-24: 开始游戏](memory.md)

</div>

!!! tip "想自己加一个？"
    每个小游戏就是一个独立的 `.html` 文件，放在 `docs/lab/games/` 下；再在 `docs/lab/` 里建一个对应的 `.md` 页面用 iframe 嵌进去，最后写进 `mkdocs.yml` 的导航即可。
