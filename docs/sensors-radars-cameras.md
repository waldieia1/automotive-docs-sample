# Sensors, Radars, and Cameras Overview

Driver Assistance Systems use sensors, radars, and cameras positioned around the vehicle to help you in different driving scenarios.

## Locations 

Use the viewer below to see all sensor, radar, and camera locations on the vehicle. 

<div class="img-viewer" style="text-align: center; max-width: 600px; margin: auto;">
  <img id="viewer-img" src="../images/ADASFrontView.png" alt="Diagram" style="width: 100%; border: 1px solid #ddd; border-radius: 4px;">
  <p id="viewer-caption" style="font-weight: bold; margin: 8px 0;">Front of Vehicle</p>
  <div>
    <button onclick="changeImg(-1)">&#8592; Prev</button>
    <button onclick="changeImg(1)">Next &#8594;</button>
  </div>
</div>

<script>
  const slides = [
    { src: "../images/ADASFrontView.png", caption: "Front of Vehicle" },
    { src: "../images/ADASRearView.png", caption: "Rear of Vehicle" },
    
  ];
  let current = 0;

  function changeImg(dir) {
    current = (current + dir + slides.length) % slides.length;
    document.getElementById("viewer-img").src = slides[current].src;
    document.getElementById("viewer-caption").textContent = slides[current].caption;
  }
</script>

## Maintenance

Debris, mud, rain, sleet, or snow can obstruct the sensors, radars, and cameras, causing system malfunctions and distorted camera views.

Make sure you clean all sensors, radars, and cameras using a lint-free cloth. Rinse away any dry grit or road salt before cleaning. 


