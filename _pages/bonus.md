---
layout: default
title: "IceCore Value Board"
permalink: /bonus/
---

<iframe
  id="value-board-frame"
  src="https://icecore-value-board.stanley100.workers.dev/"
  width="100%"
  height="1000"
  style="border:0; display:block;"
  loading="lazy"
  title="IceCore Value Board">
</iframe>

<script>
  (function () {
    const frame = document.getElementById("value-board-frame");

    window.addEventListener("message", function(event) {
      if (
        event.origin !== "https://icecore-value-board.stanley100.workers.dev" ||
        event.source !== frame.contentWindow ||
        !event.data ||
        event.data.type !== "icecore-valueboard-height"
      ) return;

      const height = Number(event.data.height);

      if (Number.isFinite(height) && height > 0) {
        frame.style.height = height + "px";
      }
    });
  })();
</script>
