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
  style="border:0; display:block;"
  loading="lazy"
  title="IceCore Farm System">
</iframe>

<script>
  window.addEventListener("message", function(event) {
    if (
      event.origin !== "https://icecore-farm.stanley100.workers.dev" ||
      event.source !== document.getElementById("farm-frame").contentWindow ||
      event.data.type !== "icecore-farm-height"
    ) return;

    document.getElementById("farm-frame").style.height =
      event.data.height + "px";
  });
</script>
