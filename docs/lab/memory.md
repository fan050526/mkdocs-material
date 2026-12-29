---
title: 记忆翻牌
description: 翻开卡片配对的小游戏
---

# 记忆翻牌

<p class="lab-desc">每次翻开两张卡片，图案相同就保留，全部配对即获胜。用最少的步数和时间试试看。</p>

<iframe class="lab-game" src="../games/memory.html" title="记忆翻牌小游戏" loading="lazy"></iframe>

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
