Let's have a little bit of fun with [color theory](https://en.wikipedia.org/wiki/RGB_color_model) using a set of RGB values derived by a seed Hash. In this tutorial, we will show how to derive a primary set of RGB colors from a hash, from which we calculate a Complimentary, [Triadic and Tetradic](https://www.color-hex.com/blog/triadic-and-tetradic-colors-12) color set.

This is our standard setup for a Hashes Trait, with an inputFn and outputFn:
```
return function(inputFn) {
    return (outputFn) => {
        inputFn(hash, outputFn);

```
Next, we set up some initialization variables for use in later functions:
```
        //initialization variables  
        let newHashes = [];
        hash = hash.slice(2); // Truncate the '0x' from the hash
        const colors = [];
        generateNewHashes(hash);
        assignColors();
```
The function generateNewHashes rearranges the 64 digit hexadecimal seed hash by choosing a starting point that is set to maxDrift characters from the start. Then it drops a character to create three 21-digit hexadecimal values, later used to derive an RGB:
```
    function generateNewHashes(hash, maxDrift) {
      // 1) Drop the first character and create a 63-digit hash in the first position of newHashes array
      newHashes.push(hash.substring(1));
      // 2) Drop the last character and create a 63-digit hash in the second position of newHashes array
      newHashes.push(hash.substring(0, hash.length - 1));
      // 3) Take a new variable called maxDrift as the character to ignore,
      //    then start the new 63-digit hash at position maxDrift+1,
      //    and then append all characters to the end of this hash from position 1 through maxDrift-1
      let partialHash = hash.substring(0, lib.maxDrift(hash)) + hash.substring(lib.maxDrift(hash) + 1);
      let newHash = partialHash.substring(lib.maxDrift(hash)) + partialHash.substring(0, lib.maxDrift(hash));
      newHashes.push(newHash);
      return newHashes;
    }
```
This function assigns a set of RGB colors based on the new hash we just created:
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
            colors[0] = [a, b, c];
            colors[1] = [b, c, a];
            colors[2] = [c, a, b];
```
Here are the calculations for a complimentary color set:
```
            //complimentary colors
            colors[3] = [(255-a), (255-b), (255-c)];
            colors[4] = [(255-b), (255-c), (255-a)];
            colors[5] = [(255-c), (255-a), (255-b)];
```

This is the math for deriving the Triadic colors:
```
            // Define Colors 7, 8 and 9 using triadic colors
            colors[6] = [(255-a), b, c];
            colors[7] = [a, (255-b), c];
            colors[8] = [a, b, (255-c)];
```
Finally, here is the math for the Tetradic colors:
```
            // Define Colors 10, 11 and 12 using tetradic colors
            colors[9] = [b, c, (255-a)];
            colors[10] = [c, (255-a), b];
            colors[11] = [(255-a), b, c];

          }
        }
```

Finally, we show off the color palette we just created by creating a set of 12 stacked rectangles, each with a separate color:
```
let canvasSize = 400;
let xStart = 0;
let yStart = 0;
let numRows = 12;  
let squareSize = canvasSize / numRows;  
let numCols = 1;  
let totalSquares = numRows * numCols;
let colorIndex = 0;

// Assumes you've already defined colors elsewhere in your script
for (let i = 0; i < colors.length; i++) {
  window['Color' + (i + 1)] = colors[i];
}

for (let i = 0; i < totalSquares; i++) {
  if (i >= totalSquares) {
    colorIndex = 0;
  } else {
    colorIndex = i % colors.length;
  }
  let x = xStart + Math.floor(i / numRows) * squareSize;  // Calculate x position for vertical rows
  let y = yStart + (i % numRows) * squareSize;  // Calculate y position
  p5.fill(colors[colorIndex]);  // Assuming p5.js functions are already initialized
  p5.rect(x, y, 400, squareSize);
}

    } //closes output function
}
```
This graphic illustrates the original, Complimentary, Triadic and Tetradic color palette we just created from the seed Hash. Enjoy!

<img width="637" alt="Screenshot 2023-08-21 at 2 17 41 PM" src="https://github.com/hashesDAO/editor/assets/70988429/3fa4519d-2941-4800-bc5d-d08b970d2c11">
