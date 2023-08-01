While there are many ways to use on-chain entropy to influence generative algorithms, let's take a look at a few examples that we use for some basic color palettes in the Hashes Traits system.

A Hash is a 64-digit hexadecimal value. While there are many ways to slice a Hash to produce 3 values for an RGB color model, we chose to use three 21-digit hash chunks and selectively ignore one digit in the Hash.  

In this p5.js code, we have a wrapper function that delivers the 64-digit Hashes from our database, along with a '0x' prescript. To initiate our script, we define some arrays and drop the '0x' to get the raw hexadecimal value.

```
        let newHashes = [];
        hash = hash.slice(2); // Truncate the '0x' from the hash 
        const colors = [];
```

Next, to show the utility of this method, we generate 64 new hexadecimal numbers, each of which is 63 digits long:

```
        function generateNewHashes(initialHash) {
          for (let n = 0; n < initialHash.length; n++) {
            let newHash = "";
            // Ignore the character at position n
            let partialHash = initialHash.substring(0, n) + initialHash.substring(n + 1);
            newHash += partialHash.substring(n);
            newHash += partialHash.substring(0, n);
            newHashes.push(newHash);
          }
        }
```

The next function assigns RGB colors to each of the new hexadecimal values, by taking three 21-digit chunks and scaling those values from 1-256: 


```
//function to assign colors to each of the 64 new hashes by taking three 21-digit chunks and converting to RGB values
        function assignColors() {
          for (let i = 0; i < newHashes.length; i++) {
            let a = newHashes[i].slice(0, 21);
            let b = newHashes[i].slice(21, 42);
            let c = newHashes[i].slice(42, 63);
            a = Math.round(parseInt(a, 16) / Math.pow(2, 76));
            b = Math.round(parseInt(b, 16) / Math.pow(2, 76));
            c = Math.round(parseInt(c, 16) / Math.pow(2, 76));
            colors[i] = [a, b, c];
          }
        }
```

Finally, to visualize the 64 different RGB colors, we created a simple algorithm that draws concentric circles, each one being smaller by reducing the diameter by the Maximum Drift of the Hash:  

```
		//initiation variables
        let canvasSize = 400;
        let xStart = 0;
        let yStart = 0;
        let colorIndex = 0;
        let diameter_factor = lib.maxDrift(hash);
        let numCircles = canvasSize / diameter_factor;

        function drawCircles(x, y, diameter, count) {
          if (diameter >= diameter_factor) {
          let index = numCircles - count;
          p5.fill(colors[index % colors.length]);
          p5.stroke(colors[index % colors.length]);
          p5.ellipse(x, y, diameter, diameter);
          let newDiameter = diameter - diameter_factor;
          drawCircles(x, y, newDiameter, count - 1);
          colorIndex = colorIndex+1;
          }
        }

        drawCircles(canvasSize / 2, canvasSize / 2, canvasSize, numCircles);
```

Here are a few example outputs using this code:
| ![](https://github.com/hashesDAO/editor/assets/70988429/2797a176-5e4b-45e4-8ae8-f164d1c020a2) | ![](https://github.com/hashesDAO/editor/assets/70988429/e0a90ad2-45ca-4f0a-9ab2-d061f0feb01c) |
|:---:|:---:|
