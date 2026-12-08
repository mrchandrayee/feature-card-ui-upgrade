# Feature Card UI Upgrade

Runnable HTML/CSS implementation reconstructed from the uploaded 11.5-second vertical tutorial.

## Visible source details transcribed from the video

The tutorial shows:
- Heading: FEATURE CARD UI UPGRADE
- Subtitle: HTML | CSS
- Two side-by-side examples: BASIC FEATURE CARD and PREMIUM FEATURE CARD
- Card number: 01
- Icon: outlined edit/pencil symbol
- Category: UI / UX
- Basic title: UI / UX Creative Design
- Premium title: Creative Design
- Paragraph: “Lorem ipsum dolor sit amet, consectetur adipisicing elit. Esse fuga adipisicing elit.”
- Footer: FOLLOW FOR MORE UI INSPIRATION

The code preview visibly includes this HTML structure:
```html
<div class="premium-card">
  <svg class="premium-liquid"></svg>
  <div class="premium-number">01</div>
  <div class="premium-icon"></div>
  <div class="premium-content">
    <div class="premium-label">UI / UX</div>
    <h3>Creative <br>Design</h3>
    <div class="premium-line"></div>
    <p>Lorem ipsum dolor sit amet...</p>
  </div>
  <div class="premium-orbit"></div>
</div>
```

The following CSS declarations are legible in the video and retained:
```css
.premium-card {
  position: relative;
  padding: 30px 36px 60px 36px;
  isolation: isolate;
  transition: all .5s ease;
  box-shadow: 0 18px 50px rgba(102, 50, 220, .13);
}
.premium-liquid {
  transform: scale(1);
  transition: transform 1s cubic-bezier(.16, 1, .3, 1);
}
.premium-card:hover .premium-liquid {
  transform: scale(5.2);
}
```

## Interaction
Hover or keyboard-focus the Premium Feature Card. Its purple liquid shape expands across the card and the text/icon adapt to the purple background. The Basic card remains static.

## Run locally
No build step or dependencies:
```bash
python3 -m http.server 8000
```
Open http://localhost:8000

## Accuracy note
The HTML structure and key CSS declarations above are transcribed from the legible editor portion of the video. The remaining styles and decorative SVG shape are completed as a working reconstruction because not every line of the original source is readable in the recording.
