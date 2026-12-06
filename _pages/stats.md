
---
layout: default
title: "IceCore Stats"
permalink: /stats/
---

<iframe
  id="icecore-stats-frame"
  src="https://icecore-stats.stanley100.workers.dev/"
  width="100%"
  height="100"
  style="display:block;width:100%;height:100px;border:0;overflow:hidden;"
  scrolling="no"
  loading="eager"
  title="IceCore Stats">
</iframe>

<script>
(function () {
  const frame = document.getElementById("icecore-stats-frame");

  window.addEventListener("message", function (event) {
    if (
      event.origin !== "https://icecore-stats.stanley100.workers.dev" ||
      event.source !== frame.contentWindow ||
      event.data.type !== "icecore-stats-height"
    ) return;

    frame.style.height = event.data.height + "px";
  });
})();
</script>
