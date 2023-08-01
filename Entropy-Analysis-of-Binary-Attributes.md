As of July 2023, 4061 Hashes have been minted since the inception of the project. Since the Traits project is about exploring ways to use the Hashes platform to add entropy into generative art (and other onchain projects...), we wanted to explore some models of entropy that one can derive from Hashes.

Hashes themselves are a 64-digit hexadecimal value, which is 256 digits long when converted into binary. We can derive various attributes from the binary values. And all hashes were minted with an optional seed phrase.

From this set of simple metrics, we can derive a quite a bit of entropy across the set of all Hashes. This post dives into the entropy in aggregate to serve as a guide for builders using the Hashes ecosystem (and random 64 digit hash values in general).

## Leading & Trailing 0s and 1s 
These binary metrics are the length of the streak of 0s or 1s at the start or end of the binary number representation.

<img> of hash tree

These values have low variability, are skewed heavily towards 1-3, and also have a long-tail distribution of larger (rare) values. Leading & Trailing 0s & 1s make great candidates for scalar values in your code. 

And since there are 4 to choose from, they can add quite a lot of predictable entropy into your algorithms.

<histograms of leading/trailing 0s/1s>

## Longest Streak of 0s and 1s 
These binary metrics are the length of the longest number of 0s or 1s in the binary number. The aggregate data point to a slightly more normal curve, with a median value of 7.

<histograms of longest 1s/0s>

## Max Drift from Center
This binary metric is the furthest distance traveled to the left or right of center in the binary tree branch. 

It is a much larger integer value than the Longest Streak of 0s/1s, and has an even more normal distribution, with quite a long tail for large values. 

The median value is 18 with a standard deviation of 8. 

<max drift>

## Count of 0s & 1s
While these are seemingly simple binary metrics - the count of all 0s or 1s in a 256 character binary representation - they produce the most normal curve for all the binary attributes of our 64 character hexadecimal hashes. 

We can easily index this binary attribute by dividing by the mean of 128 to indexes the dataset around 1. 

<count 1s 0s>
## Length of seed phrase
Finally, the length of the seed phrase produces a huge amount of variability, especially at the extreme. There are a large number of hashes with no seed phrases, and two seed phrases are over 20k characters long as they contain the abstract of the Bitcoin Whitepaper:

<seed phrase>

To see the full analysis including all the first 4061 hashes, please check out this [Google Sheets](https://docs.google.com/spreadsheets/d/1W5H8TBX17SNKnsjlhbh796VLkT0BtiXa5CBgn01rKvQ/edit?usp=sharing).
