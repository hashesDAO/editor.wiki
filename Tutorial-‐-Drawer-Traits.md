In this tutorial, we describe how to implement a simple Drawer Trait. In this example, we're creating an 8x8 grid of squares, each with a different color that is derived from some hexadecimal math from the seed Hash.

Our standard header for the Traits system sets up an input function (i.e. the prior context of other Traits) and an output function.

```
return function(inputFn) {
    return (outputFn) => {
        inputFn(hash, outputFn);
```

Next, we initialize a few variables to enable this simple set of generative squares:
```
        //initialization variables  
        let newHashes = [];
        hash = hash.slice(2); // Truncate the '0x' from the hash 
        const colors = [];
        generateNewHashes(hash);
        assignColors();
```

The generateNewHashes function takes a 64 digit hexadecimal value (i.e. the Hash), drops a character, and rearranges the hexadecimal values to create 64 hashes from the initial seed Hash. We drop the character to use three 21-digit hexadecimal chunks that derive RGB values. 
```
function generateNewHashes(initialHash) {
  for (let n = 0; n < initialHash.length; n++) {
    let newHash = "";
    // Ignore the character at position n
    let partialHash = initialHash.substring(0, n) + initialHash.substring(n + 1);
    // Start the first chunk at character hash[n+1]
    newHash += partialHash.substring(n);
    // Append characters from position 0 to n-1
    newHash += partialHash.substring(0, n);
    newHashes.push(newHash);
  }
}
```
The assignColors function takes the array of 64 newHashes and calculates an RGB value from the three 21-digit hexadecimal chunks. Then we assign the color array to a set of 64 colors, from Color1, Color2, ... Color64:

```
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
  //this loop assigns the colors array to variables Color1, Color2...to Color64
  for (let i = 0; i < colors.length; i++) {
    window['Color' + (i + 1)] = colors[i];
  }
```

Finally, in this block, we draw the 8x8 grid of squares, each with a unique color derived from the seed Hash:

```
      let squareSize = 50;
      let xStart = 0;
      let yStart = 0;
      //loop that draws the squares
      for (let i = 0; i < 64; i++) {
        let colorIndex = i % colors.length;
        let x = xStart + (i % 8) * squareSize;
        let y = yStart + Math.floor(i / 8) * squareSize;
        p5.fill(colors[colorIndex]);
        p5.square(x, y, squareSize);
      }
    } //closes output function
}
```
This simple script shows how to use entropy from seed Hashes to derive 64 colors and draw a grid of 8x8 squares. 

 
<img width="826" alt="Screenshot 2023-08-21 at 1 10 26 PM" src="https://github.com/hashesDAO/editor/assets/70988429/5b2e8f21-adf7-49c3-b871-892466da0cea">
