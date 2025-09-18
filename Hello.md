<h1>👋 Hello World!</h1>

$brandColor: darkorchid;

body {
  font-family: system-ui, sans-serif;
  background: linear-gradient(to bottom,
    $brandColor,
    darken($brandColor, 15%)
  );
  color: white;
  height: 100vh;
  margin: 0;
  display: grid;
  place-items: center;
}

document.getElementsByTagName("h1")[0].style.fontSize = "6vw";
