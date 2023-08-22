This is a really simple example about how to add a repeater function that uses P5.JS's [Push & Pop](http://learn.digitalharbor.org/courses/creative-programming/lessons/p5-js-transformations-push-and-pop/) functionality to repeat the canvas in horizontal segments. It uses the [Binary Attributes](https://github.com/hashesDAO/editor/wiki/Native-Binary-Attributes) `maxDrift` and `longestStreakof0s`.

First, we start with a few deterministic variables to skew the X and Y of the canvas:
``` 
const skewX = lib.maxDrift(hash) / 10;
const skewY = lib.longestStreakOf0s(hash) / 10;
```

Then, we write the basic input and output functions:

```
return function (inputFn) {
  return function (outputFn) {

```

Finally, we push the canvas, use an applyMatrix function with the skew variables, call the input function, and the pop the canvas back into place:

```
      p5.push();
      p5.applyMatrix(1, skewX, 0, skewY, 0, 0);
      inputFn(outputFn);
      p5.pop();
  };
};
```

These example outputs include the stack of traits for the simple [Background Gradient Trait](https://github.com/hashesDAO/editor/wiki/Tutorial-%E2%80%90-Pre%E2%80%90Processor-Traits) combined with this horizontal repeater Trait:

<img width="869" alt="Screenshot 2023-08-22 at 3 38 12 PM" src="https://github.com/hashesDAO/editor/assets/70988429/b6dfe904-adcc-493e-a584-60f09e9817bc">
