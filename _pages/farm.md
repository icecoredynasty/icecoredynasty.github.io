---
layout: default
title: "IceCore Farm System"
permalink: /farm/
---

<iframe
  id="farm-frame"
  src="https://icecore-farm.stanley100.workers.dev/"
  width="100%"
  height="1000"
  style="border:0; display:block; overflow:hidden;"
  loading="lazy"
  scrolling="no"
  title="IceCore Farm System">
</iframe>

<script>
  (function() {
    var frame = document.getElementById("farm-frame");
    var workerOrigin = "https://icecore-farm.stanley100.workers.dev";

    window.addEventListener("message", function(event) {
      if (
        event.origin !== workerOrigin ||
        event.source !== frame.contentWindow ||
        !event.data ||
        event.data.type !== "icecore-farm-height"
      ) return;

      var height = Number(event.data.height);
      if (Number.isFinite(height) && height > 0) {
        frame.style.height = Math.ceil(height) + "px";
      }
    });
  })();
</script>
