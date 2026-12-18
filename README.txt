Sria Surprise Website - Music Asset

File:
  assets/background-music.wav

This is an original, gentle piano-like instrumental loop created for your surprise website.

Add this inside the <body> of index.html:
<audio id="bgMusic" src="assets/background-music.wav" loop preload="auto"></audio>
<button id="musicToggle" type="button">♫ MUSIC ON</button>

Add this before </body>:
<script>
const bgMusic = document.getElementById('bgMusic');
const musicToggle = document.getElementById('musicToggle');
bgMusic.volume = 0.22;

musicToggle.addEventListener('click', async () => {
  if (bgMusic.paused) {
    try {
      await bgMusic.play();
      musicToggle.textContent = '♫ MUSIC OFF';
    } catch (e) {
      musicToggle.textContent = 'TAP TO PLAY MUSIC';
    }
  } else {
    bgMusic.pause();
    musicToggle.textContent = '♫ MUSIC ON';
  }
});
</script>

Note:
Browsers often block sound from autoplaying before a user interaction.
The most reliable experience is to start music when the visitor taps the first
button ("YES, I WANT TO KNOW"). Keep the same audio element outside both page
sections so music continues when the second page opens.
