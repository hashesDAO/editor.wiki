Conceptually, you can think of the Hashes Traits canvas as having four different types of Traits.

* Drawers
* Pre-Processors
* Repeaters
* Post-Processors 

Here is an overview of each type of Trait, with a link in the sidebar to a tutorial for how to implement a simple version of each. 

### Drawer Traits: 
These traits are responsible for drawing shapes and other graphical elements on the canvas. They take a canvas context as input and draw on it using various p5.js functions. [Drawer Traits](https://github.com/hashesDAO/editor/wiki/Tutorial-%E2%80%90-Drawer-Traits) can also take a hash value as input and use it to modify their behavior, such as changing the color or position of the shapes they draw.

### Pre-processor Traits: 
These traits are used to modify the canvas context before drawing takes place. They can be used to set up the background, adjust the stroke or fill color, or perform any other necessary setup tasks. [Pre-processor Traits](https://github.com/hashesDAO/editor/wiki/Tutorial-%E2%80%90-Pre%E2%80%90Processor-Traits) take a canvas context as input, modify it, and then call the next trait in the chain using the inputFn(outputFn) pattern.

### Repeater Traits: 
These traits repeat the execution of a given set of traits, allowing for the creation of repeating patterns or textures. [Repeater Traits](https://github.com/hashesDAO/editor/wiki/Tutorial-%E2%80%90-Repeater-Traits) take a set of traits as input, along with a number of repetitions, and then execute those traits multiple times using the inputFn(outputFn) pattern.

### Post-processor Traits: 
These traits are responsible for performing any final modifications to the canvas context after all other traits have been executed. They can be used to apply filters, rearrange pixels, or perform any other necessary cleanup tasks. [Post-processor Traits](https://github.com/hashesDAO/editor/wiki/Tutorial-%E2%80%90-Post-Processor-Traits) take a canvas context as input, modify it, and then return it as output.

Next up, see the [Native Binary Attributes](https://github.com/hashesDAO/editor/wiki/Native-Binary-Attributes) that come out of the box with Hashes Traits.