# Pigment

Turn any photo into a paint-by-number template, print it at the exact size of your canvas, and paint it with the acrylics you already own.

**[Try Pigment online](https://jackrwilson.github.io/Pigment/)**

Pigment is a single HTML file that runs in your browser. There is nothing to install, no account and no server. Your photo never leaves your computer.

<p align="center">
  <img src="image-example.png" alt="The original example image" width="32%">
  <img src="assets/image-example-painted.png" alt="The same image reduced to a limited set of paint colors" width="32%">
  <img src="assets/image-example-template.png" alt="The matching numbered outline template" width="32%">
</p>
<p align="center"><em>Original image → painted preview → numbered template</em></p>

Try Pigment with `image-example.png`, or use any photo of your own.

## Getting started

1. Open **[Pigment online](https://jackrwilson.github.io/Pigment/)** in a modern browser (Chrome, Edge, Firefox or Safari). Or, to run it offline, download or clone this repository and open `pigment.html`.
2. Optional: install it as an app from your browser's address bar or menu, so it opens in its own window.
3. Click the **?** button at the top any time for the built-in guide and app tour.

## How it works

### 1. Generating tab: make the template

<img src="assets/screenshot-generating.png" alt="The Generating tab, with photo, size and color settings on the left and the painted preview on the right">

- **Photo:** upload a photo, then crop it if you only want part of it.
- **Size:** pick your paper, then the painting's width and height. It starts at the full paper; enter your canvas size, such as 8 × 10 in, and the photo is cropped to fit. The chain button keeps the width and height in proportion.
- **Settings:** choose how many colors to use (up to 30), how much to flatten small detail, and the narrowest region you want to paint.
- **Preview:** switch between the original photo, the painted result and the numbered template. Inch rulers show the printed size. **Print Preview** shows the template on the sheet of paper.
- **Bigger than your paper:** a painting larger than the paper, such as 20 × 24 in on Letter, is split automatically across several sheets. Print Preview shows where the sheets meet, and **Print** prints them all. Cut each sheet along its dotted lines and tape them together in the order printed on them.
- The status bar shows the number of colors and regions, any regions too small to number, and a difficulty level from Beginner to Expert.
- **Print** the template, then click **Use in Painting tab**.

### 2. Paint it

1. Tape the template over a sheet of graphite (transfer) paper, on top of your canvas.
2. Trace the outlines with a pen or pencil. Tracing the numbers is optional; they show through some paints unless erased first.
3. Remove the template and graphite paper, then paint each region with its numbered color.
4. Let it dry for 24 hours, then spray with acrylic sealer: 3 coats, 20 minutes apart.

### 3. Painting tab: mix and track

<img src="assets/screenshot-painting.png" alt="The Painting tab, with each color's mixing recipe on the left and painting progress on the right, the selected color highlighted">

- **Colors:** each color in the painting, with a recipe to mix it from **your** paints. Click **Paints** to choose the paints you own from the catalog, or add your own custom paints.
- **Shopping cart:** when your paints can't mix some colors well, the cart suggests a few paints to buy.
- **Color view:** expand any color to full screen to hold a test swatch up against it.
- **Progress:** click regions as you paint them. Progress mode shows only the finished regions in color, and the progress bar fills as you go.

## Materials

- Canvas or canvas board
- Acrylic paints and brushes
- A tabletop easel
- A printer and paper
- Graphite (transfer) paper and tape
- A pen or pencil for tracing
- Toothpicks or a palette knife for mixing
- Acrylic sealer spray

## Saving your work

- Everything saves automatically in your browser, so you can close the page and pick up where you left off.
- **Save** downloads a single project file with the photo, template, settings and painting progress. **Load** opens it again on any computer.
- **New** starts over. Clearing your browser data also removes any work you haven't saved to a file.

## Project files

| File | What it is |
| --- | --- |
| `index.html` | Redirects the GitHub Pages address to `pigment.html` |
| `pigment.html` | The whole app: styles, page and script in one file. A comment at the top maps out its sections. |
| `assets/` | Icons, the web app manifest, and the example's painted preview and template |
| `image-example.png` | The example image above, to try the app with |
