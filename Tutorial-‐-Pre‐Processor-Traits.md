This is a simple tutorial to set up a gradient background in Traits with colors derived from the hexadecimal values of the seed Hash. The first color comes from the seed Hash and the second color is its complimentary pair.

First, some initial code that we need for the input and output functions to run:
```
return function (inputFn) {
    return (outputFn) => {
        inputFn(hash, outputFn);

```
Next, we create a setup function that calls createCanvas and drawGradient functions (below):
```
        function setup() {
            createCanvas(400, 400);
            drawGradient();
        }

```
Next comes the drawGradient function, the first part are setup variables:
```
        function drawGradient() {
            let hexchar;
            let num;
            let coordinates = [];
```
This code derives a set of RGB values from the seed Hash, then assigns them to Color1 and Color2:

```
            for (let i = 0; i < hash.length; i++) {
                hexchar = hash.substr(i, 1);
                num = parseInt(hexchar, 16);
                coordinates[i] = Math.round(num);
            }
            let trimmedHashA = hash.slice(0, 63);
            let a = trimmedHashA.slice(0, 21);
            let b = trimmedHashA.slice(21, 42);
            let c = trimmedHashA.slice(42, 63);
            a = Math.round(parseInt(a, 16) / Math.pow(2, 76));
            b = Math.round(parseInt(b, 16) / Math.pow(2, 76));
            c = Math.round(parseInt(c, 16) / Math.pow(2, 76));
            let Color1 = p5.color(a, b, c);
            let Color2 = p5.color(255-a, 255-b, 255-c);
```

Finally, we use lerpColor to create a simple gradient between the Color1 and Color2 across the horizontal plane of the canvas, and then close out the script:

```
            for (let x = 0; x < p5.width; x++) {
                let inter = p5.map(x, 0, p5.width, 0, 1);
                let lerpedColor = p5.lerpColor(Color1, Color2, inter);
                p5.stroke(lerpedColor);
                p5.line(x, 0, x, p5.height);
            }
        }

        // Call drawGradient() initially
        drawGradient();
    }
}
```

<img width="854" alt="Screenshot 2023-08-22 at 3 24 04 PM" src="https://github.com/hashesDAO/editor/assets/70988429/361678cd-5946-4699-88e4-0d5d72990cbb">
