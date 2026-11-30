# Stars

A slowly spinning night sky with twinkling stars and neon shooting stars.

## Description

Stars fills the screen with a night sky that turns very slowly. The stars twinkle on their own. A few are bigger and glow more, and some have a light blue or purple tint.

Move your mouse and the sky shifts a little the other way. Stars that are "closer" move more than the far ones, so it feels like it has depth.

Every few seconds a shooting star flies toward the bottom left. It has a white head, a neon tail (cyan, pink, purple or green) and leaves tiny sparks behind. Click anywhere to launch one yourself.

Bigger screens get more stars. It uses plain HTML, CSS and JavaScript, so there is nothing to install.

### Screenshots

https://github.com/arunreddyyy/Skyfall/blob/9ea954d4dcb6e9bd9fc155be8b79dc5e36b4dec4/Screenshot%20(185).png
https://github.com/arunreddyyy/Skyfall/blob/9ea954d4dcb6e9bd9fc155be8b79dc5e36b4dec4/Screenshot%20(186).png
https://github.com/arunreddyyy/Skyfall/blob/9ea954d4dcb6e9bd9fc155be8b79dc5e36b4dec4/Screenshot%20(187).png

## Getting Started

### Dependencies

- A modern browser (Chrome, Firefox, Safari or Edge)

### Installing

- Download or clone this repo
- Keep `index.html`, `script.js` and `style.css` in the same folder

```
git clone https://github.com/arunreddyyy/Skyfall.git
```

### Executing program

- Open `index.html` in your browser
- Move your mouse to shift the sky
- Click anywhere to launch a shooting star

## Help

**The sky doesn't move with my finger on my phone.**
The depth effect follows the mouse, so it only works on a computer. Tapping still launches a shooting star on most phones.

**It runs slowly.**
Every star has a glow, which is heavy on old devices. In `makeStars()` in `script.js`, raise the number `4000` to get fewer stars.

**I want more or fewer shooting stars.**
Look at the `loop()` function in `script.js`. The numbers `2000 + Math.random() * 3000` are the time between them in milliseconds.

**I want the sky to spin faster.**
Change the `0.00015` value in the `draw()` function.

## AI Usage

I used AI to help with two parts of `script.js`: `makeStars()` (placing the stars in a circle) and the part of `drawFalling()` that draws the shooting star tail.

I wrote the rest myself. The estimated AI share of the project code is about 20%.

## License

This project is licensed under the MIT License - see the LICENSE file for details
