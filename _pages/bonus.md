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
  window.addEventListener("message", function(event) {
    if (
      event.origin !== "https://icecore-value-board.stanley100.workers.dev" ||
      event.source !== document.getElementById("value-board-frame").contentWindow ||
      event.data.type !== "icecore-value-board-height"
    ) return;

    document.getElementById("value-board-frame").style.height =
      event.data.height + "px";
  });
</script>
