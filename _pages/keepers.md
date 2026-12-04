---
layout: default
title: "IceCore Manager Board"
permalink: /keepers/
---

<div style="width: 100%; margin: 0; padding: 0;">
  <iframe
    id="icecore-manager-frame"
    src="https://icecore-manager-board.stanley100.workers.dev/"
    title="IceCore Manager Board"
    width="100%"
    height="1000"
    style="display: block; width: 100%; height: 1000px; border: 0;"
    loading="lazy"
    scrolling="no">
  </iframe>
</div>

<script>
(function () {
  const frame = document.getElementById("icecore-manager-frame");

  if (!frame) return;

  const allowedOrigin =
    "https://icecore-manager-board.stanley100.workers.dev";

  window.addEventListener("message", function (event) {
    if (event.origin !== allowedOrigin) return;
    if (event.source !== frame.contentWindow) return;

    if (
      !event.data ||
      event.data.type !== "icecore-value-board-height"
    ) return;

    const height = Number(event.data.height);

    if (!Number.isFinite(height)) return;
    if (height < 300 || height > 20000) return;

    frame.style.height = height + "px";
  });
})();
</script>
