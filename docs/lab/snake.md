---
title: 贪吃蛇
description: 经典贪吃蛇小游戏
---

# 贪吃蛇

<p class="lab-desc">方向键 / WASD / 滑动控制方向，空格暂停；吃到红色果实得 10 分，撞墙或咬到自己就结束。</p>

<iframe class="lab-game" src="../games/snake.html" title="贪吃蛇小游戏" loading="lazy"></iframe>

<script>
  (function () {
    var frame = document.querySelector('.lab-game');
    window.addEventListener('message', function (event) {
      if (frame && event.source === frame.contentWindow &&
          event.data && event.data.type === 'lab-game-height') {
        frame.style.height = event.data.height + 'px';
      }
    });
  })();
</script>
