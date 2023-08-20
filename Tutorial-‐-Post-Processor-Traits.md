In this tutorial, we'll use a Hash as seed value to implement a simple glitch filter as a Post Processor Trait.

As a reminder Post Processor Traits are responsible for performing any final modifications to the canvas context after all other traits have been executed. Post-processor traits take a canvas context as input, modify it, and then return it as output.

<img width="802" alt="Screenshot 2023-08-20 at 4 50 13 PM" src="https://github.com/hashesDAO/editor/assets/70988429/68165c13-3818-44d9-81d1-51caacd0ac22">


To start the script, we use the following code to declare the canvas context that is assumed to be created by other Traits:

```  return function(inputFn) {
        return function(outputFn) {
           inputFn(outputFn);
           p5.loadPixels();
```

Next, we set up some data from the Hashes library to use as entropy later in the script. Specifically, we're loading the longestStreakOf0s, longestStreakOf1s, and then set a simple if/then statement to choose the largest of the two values:

```
        hash = hash.slice(2);
        let zeros = lib.longestStreakOf0s(hash);
        let ones = lib.longestStreakOf1s(hash);
        let applySize = Math.max(zeros, ones);
```

Next, we run some binary math to count the number of 0s and 1s in the binary representation of the hash:

```
        ////these functions calculate binary math for count0s and count1s
             //counts number of 0s or 1s
             function countOccurrences(string, char) {
              let count = 0;
              for (let i = 0; i < string.length; i++) {
                if (string[i] === char) {
                  count++;
                }
              }
              return count;
            }
            //converts hext to binary with full precision            
            function hexToBinary(hexValue) {
              const hexToBinaryMap = {
                '0': '0000', '1': '0001', '2': '0010', '3': '0011',
                '4': '0100', '5': '0101', '6': '0110', '7': '0111',
                '8': '1000', '9': '1001', 'a': '1010', 'b': '1011',
                'c': '1100', 'd': '1101', 'e': '1110', 'f': '1111'
              };
              let binaryString = '';
              for (let i = 0; i < hexValue.length; i++) {
                const hexDigit = hexValue[i].toLowerCase();
                binaryString += hexToBinaryMap[hexDigit];
              }
              return binaryString;
            }
            let binaryValue = hexToBinary(hash);       
            let count0s = countOccurrences(binaryValue, '0');
            let count1s = countOccurrences(binaryValue, '1');
```

This applyGlitch function uses a number of different calculations to provide a *deterministic* glitch to the canvas, based on entropy coming directly from the seed Hash. Specifically, we're using:

* count0s
* count1s 
* maxDrift

And we set up the deterministicRandom variable to introduce noise without using a random() function:

```
        function applyGlitch(x, y, w, h, shiftAmount, count0s, count1s) {
            for (let offsetY = 0; offsetY < h; offsetY++) {
                let normalizedOffsetY = p5.map(offsetY, 0, h, 0, 1);
                let ratio = (count0s/count1s);    
                // Introduce variability based on the normalizedOffsetY
                let variabilityFactor = p5.map(normalizedOffsetY, 0, 1, ratio, lib.maxDrift(hash));
                let deterministicRandom = p5.floor(p5.map(p5.noise(normalizedOffsetY * variabilityFactor), 0, 1, -shiftAmount, shiftAmount + 1));                
                for (let i = 0; i < w; i++) {
                  let srcX = i;
                  let srcY = offsetY + deterministicRandom;
                  srcY = p5.constrain(srcY, 0, p5.height - 1);
                  let srcColor = p5.get(x + srcX, y + srcY);
                  p5.set(x + i, y + offsetY, srcColor);
                }
              }
          //this updates the Canvas with the post processor
          p5.updatePixels();
        }
```

Finally, we call the applyGlitch function with a number of variables and close out the inputFn and outputFn:

```
      // Apply glitch to a selection of the Canvas based on applySize, count0s and count1s for entropy 
      applyGlitch(0, p5.height / (applySize / 2), p5.width, p5.height / (applySize / 2), 10, count0s, count1s); 
    }
  }
```

While this script creates a simple glitch algorithm, we like that it's *deterministic* and applies the unique entropy from each seed Hash. Combined with other visual Traits that produce unique colors, it can provide the basis for some fun outputs!

 
