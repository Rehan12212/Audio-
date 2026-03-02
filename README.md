<!DOCTYPE html>
<html>
<head>
  <title>Welcome...</title>
  <style>
    body {
      margin: 0;
      background: black;
      color: white;
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      overflow: hidden;
    }

    #loading {
      font-size: 28px;
      animation: blink 1s infinite;
    }

    @keyframes blink {
      50% { opacity: 0.3; }
    }
  </style>
</head>
<body>

<div id="loading">Loading...</div>

<audio id="welcomeSound">
  <source src="data:audio/mpeg;base64,BASE64_AUDIO_HERE" type="audio/mpeg">
</audio>

<script>
const audio = document.getElementById("welcomeSound");
audio.volume = 1.0;

// Try autoplay immediately
window.onload = function() {
  setTimeout(() => {
    audio.play().catch(() => {
      // If blocked, wait for first interaction
      document.body.addEventListener("click", () => {
        audio.play();
      }, { once: true });
    });

    // Visual surprise flash
    document.body.style.background = "white";
    document.body.style.color = "black";
    document.getElementById("loading").innerText = "WELCOME!";
  }, 2500); // 2.5 second delay for surprise
};
</script>

</body>
</html>
