# Jumping Frog

You click the frog. The frog jumps. The counter goes up. It is not a deep game, it is a frog.

**▶︎ [Live demo](https://jumpingfrog.saturnhati.com)**

## What it does

- One click = one jump, with animation and shadow — all in CSS.
- A jump counter, because numbers going up are fun.
- After a random number of jumps (between 20 and 90) the frog gets tired and changes expression.
- Ten jumps later... something happens. No spoilers.

> ⚠️ **Flashing lights warning.** At the end there is a fast flashing effect, and first a modal asks whether you have epilepsy: if you answer yes, the flashing does not start. If flashing bothers you in general, avoid reaching the end.

## How it is built

Three files and nothing else: `index.html`, `css/style.css`, `js/index.js`. No build step, no dependencies, no framework.

- The jump is a CSS class added on click and removed after 1.5s with `setTimeout`.
- The tiredness threshold is a number picked at random from an array, so every run is different.
- The frog images are three: normal, crying, dead.

Fonts from Google Fonts and icons from FontAwesome via CDN: without network the app works, but without those two things.

🇬🇧 English · [Italiano](README.it.md)

## Run it

Open `index.html` in the browser, or:

```bash
python3 -m http.server 8000
```

## License

[MIT](LICENSE)
