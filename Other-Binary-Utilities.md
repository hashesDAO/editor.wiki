In this tutorial, we show a few ways to combine the [Native Binary Attributes](https://github.com/hashesDAO/editor/wiki/Native-Binary-Attributes) to give you more ways to add entropy into your Traits project.

This simple p5.js code snippet sets up some variables:

```
let hexValue = hash;
let count0s = 0;
let count1s = 0;
```

Next we slice off the "0x" part of the hexadecimal Hash value:
```
hexValue = hexValue.slice(2);
```

## Function hexToBinary
This function converts the 64-digit hexadecimal value into binary code with full precision (without the binary map, Javascript's `bigint` will fail around 56 characters. 
```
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
let binaryValue = hexToBinary(hexValue);   
```

## Function to Count 0s and 1s
Now that we have the `binaryValue`, we can create a function to count the 0s or 1s:
```
function countOccurrences(string, char) {
  let count = 0;
  for (let i = 0; i < string.length; i++) {
    if (string[i] === char) {
      count++;
    }
  }
  return count;
}
count0s = countOccurrences(binaryValue, '0');
count1s = countOccurrences(binaryValue, '1');
```

## Function Percent0s & Percent1s
Finally, we can calculate the percentage of total 0s or 1s in the binary string: 
```
let percent0s = count0s / binaryValue.length;
let percent1s = count1s / binaryValue.length;
```

For an overview of the distribution of Count0s and Count1s across the set of seed Hashes, see [entropy analysis](https://github.com/hashesDAO/editor/wiki/Entropy-Analysis-of-Binary-Attributes#count-of-0s--1s).
