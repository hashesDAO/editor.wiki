The Hashes Traits system comes with a set of native binary attributes from seed Hashes, which can be used entropy for your projects. Each seed Hash is a 64-digit hexadecimal number, which can be converted into a 256-digit binary number. TheHashes.xyz has a [visual](https://thehashes.xyz/perceive) and example for these binary attributes:

<img width="1180" alt="Screenshot 2023-08-22 at 1 51 39 PM" src="https://github.com/hashesDAO/editor/assets/70988429/f5d92cc4-bb66-4e27-ad62-d8a7fe5baa8c">

Here are native binary attributes that Traits supports: 
 

## Leading 0s
* Length of the streak of 0's at the start of the binary value.
* `lib.leading0s(hash)`

## Leading 1s 
* Length of the streak of 0's at the start of the binary value
* `lib.leading1s(hash)`

## Trailing 0s 
* Length of the streak of 0's at the end of the binary value 
* `lib.trailing0s(hash)`

## Trailing 1s
* Length of the streak of 0's at the end of the binary value 
* `lib.trailing1s(hash)`

## Longest Streak of 0s
* Length of the streak of 0's in the binary value representation 
* `lib.longestStreakOf0s(hash)`

## Longest Streak of 1s
* Length of the streak of 1's in the binary value representation 
* `lib.longestStreakOf1s(hash) `

## Max Drift from center
* The furthest distance (either left or right) traveled from the center of the binary tree branch.
* `lib.maxDrift(hash)`

To explore some additional binary attributes that can be constructed with these simple attributes, see [Complex Binary Attributes](https://github.com/hashesDAO/editor/wiki/Complex-Binary-Attributes), or check out [Entropy Analysis of Binary Attributes](https://github.com/hashesDAO/editor/wiki/Entropy-Analysis-of-Binary-Attributes) for some high level statistics.




