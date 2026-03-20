# Client Hand-Off Guide: Proof of Life Podcast

Welcome to the **Proof of Life** website! This site was built to be fast, responsive, and incredibly easy to update without needing a developer every time.

## 🎨 Tweaking Colors
The colors are completely centralized. If you want to change the "Terracotta" or "Sage" across the entire site, open `index.html` and look at the very top under `<style>`.

You will see:
```css
:root {
  --terracotta: #C1593C;
  --terracotta-light: #D97B5A;
  --sage: #6B7F5E;
  --cream: #F5EFE4;
  /* ... */
}
```
Simply change the HEX code (e.g. `#C1593C`) to any new color, save the file, and refresh your browser. The buttons, backgrounds, and accents will universally update!

## 🎙 Adding New Episodes
Adding a new episode to the **Episodes** page involves copying and pasting one block of HTML.

1. Scroll down to where you see `<!-- ═══ EPISODES ═══ -->` in `index.html`.
2. Find an existing episode block, which looks exactly like this:
```html
<div class="episode-row">
  <div class="ep-row-num">07</div>
  <div class="ep-row-content">
    <div class="ep-row-title">Your New Episode Title Here</div>
    <div class="ep-row-meta">
      <span class="ep-tag">Motherhood</span>
      <span class="ep-date">Nov 19, 2025</span>
    </div>
  </div>
  <div class="ep-row-right">
    <span class="ep-len">45 min</span>
    <div class="ep-play" style="background:var(--terracotta);">
      ...
    </div>
  </div>
</div>
```
3. Copy that exact block and paste it above the others so it's at the top of the list.
4. Update the `07`, Title, Tag (`Motherhood`, `Marriage`, or `Entrepreneurship`), Date, and Length.
5. Save the file. The filter buttons will automatically recognize your newly added tags!

## 🎧 Video and Audio Assets
- Keep your logo at `img/proof-logo.png`.
- Replace the video in `video/mixkit-539-360.mp4` with an actual podcast trailer or behind-the-scenes loop of the hosts if desired!
- The main audio file is playing from `media/the_mountain-podcast-492808 (1).mp3`.
