---
layout: default
title: "IceCore InSeason Salary Cap"
permalink: /cap/
---

<iframe
  id="payroll-frame"
  src="https://icecore-payroll.stanley100.workers.dev/"
  width="100%"
  height="1000"
  style="border:0; display:block;"
  loading="lazy"
  title="IceCore Salary Cap">
</iframe>

<script>
  window.addEventListener("message", function(event) {
    if (
      event.origin !== "https://icecore-payroll.stanley100.workers.dev" ||
      event.source !== document.getElementById("payroll-frame").contentWindow ||
      event.data.type !== "icecore-payroll-height"
    ) return;

    document.getElementById("payroll-frame").style.height =
      event.data.height + "px";
  });
</script>
