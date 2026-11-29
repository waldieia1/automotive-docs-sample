# Sensors, Radars, and Cameras Overview

<div class="img-viewer" style="text-align: center; max-width: 600px; margin: auto;">
  <img id="viewer-img" src="../images/ADASFrontView.png" alt="Diagram" style="width: 100%; border: 1px solid #ddd; border-radius: 4px;">
  <p id="viewer-caption" style="font-weight: bold; margin: 8px 0;">Step 1: Front of Vehicle</p>
  <div>
    <button onclick="changeImg(-1)">&#8592; Prev</button>
    <button onclick="changeImg(1)">Next &#8594;</button>
  </div>
</div>

<script>
  const slides = [
    { src: "../images/ADASFrontView.png", caption: "Step 1: Front of Vehicle" },
    { src: "../images/ADASRearView.png", caption: "Step 2: Rear of Vehicle" },
    { src: "assets/image3.png", caption: "Step 3: Final Assembly" }
  ];
  let current = 0;

  function changeImg(dir) {
    current = (current + dir + slides.length) % slides.length;
    document.getElementById("viewer-img").src = slides[current].src;
    document.getElementById("viewer-caption").textContent = slides[current].caption;
  }
</script>
