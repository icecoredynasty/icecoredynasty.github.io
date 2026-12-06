
---
layout: default
title: "IceCore Manager Board"
permalink: /login/
---

<div style="width: 100%; margin: 0; padding: 0;">
  <iframe
    id="icecore-manager-frame"
    src="https://icecore-manager-board.stanley100.workers.dev/"
    title="IceCore Manager Board"
    width="100%"
    height="1000"
    style="display: block; width: 100%; height: 1000px; border: 0; overflow: hidden;"
    scrolling="no"
    loading="eager">
  </iframe>
</div>

<script>
  (function () {
    const frame = document.getElementById("icecore-manager-frame");

    window.addEventListener("message", function (event) {
      if (
        event.origin !== "https://icecore-manager-board.stanley100.workers.dev" ||
        event.source !== frame.contentWindow ||
        !event.data ||
        event.data.type !== "icecore-manager-height"
      ) return;

      const height = Number(event.data.height);

      if (Number.isFinite(height) && height > 0) {
        frame.style.height = height + "px";
      }
    });
  })();
</script>
