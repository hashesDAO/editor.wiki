As of July 2023, 4061 Hashes have been minted since the inception of the project. Since the Traits project is about exploring ways to use the Hashes platform to add entropy into generative art (and other onchain projects...), we wanted to explore some models of entropy that one can derive from Hashes.

Hashes themselves are a 64-digit hexadecimal value, which is 256 digits long when converted into binary. We can derive various attributes from the binary values. And all hashes were minted with an optional seed phrase.

From this set of simple metrics, we can derive a quite a bit of entropy across the set of all Hashes. This post dives into the entropy in aggregate to serve as a guide for builders using the Hashes ecosystem (and random 64 digit hash values in general).

## Leading & Trailing 0s and 1s 
These binary metrics are the length of the streak of 0s or 1s at the start or end of the binary number representation.

<img width="1194" alt="hashtree" src="https://github.com/hashesDAO/editor/assets/70988429/e90dcda8-fdf6-4e83-91e2-611760de92d4">

These values have low variability, are skewed heavily towards 1-3, and also have a long-tail distribution of larger (rare) values. Leading & Trailing 0s & 1s make great candidates for scalar values in your code. 

And since there are 4 to choose from, they can add quite a lot of predictable entropy into your algorithms.

<img width="497" alt="leading0s" src="https://github.com/hashesDAO/editor/assets/70988429/c7f5fef7-9cf4-468c-bb03-ea8ba9ddc634">

<img width="500" alt="leading1s" src="https://github.com/hashesDAO/editor/assets/70988429/e45ecdca-6879-4b2f-ad3f-cc5fac475eb7">

<img width="498" alt="trailing0s" src="https://github.com/hashesDAO/editor/assets/70988429/2f97e827-6eda-459d-94dd-0f9b3916ac56">

<img width="498" alt="trailing1s" src="https://github.com/hashesDAO/editor/assets/70988429/450e81f0-9730-49a1-9526-39d82040228f">

## Longest Streak of 0s and 1s 
These binary metrics are the length of the longest number of 0s or 1s in the binary number. The aggregate data point to a slightly more normal curve, with a median value of 7.

<img width="497" alt="streak0s" src="https://github.com/hashesDAO/editor/assets/70988429/064ce6cd-1398-4db2-8340-b533a084d346">

<img width="497" alt="streak1s" src="https://github.com/hashesDAO/editor/assets/70988429/1c01eb35-fd92-4901-a046-5198219dee2f">


## Max Drift from Center
This binary metric is the furthest distance traveled to the left or right of center in the binary tree branch. 

It is a much larger integer value than the Longest Streak of 0s/1s, and has an even more normal distribution, with quite a long tail for large values. 

The median value is 18 with a standard deviation of 8. 

<img width="498" alt="max_drift" src="https://github.com/hashesDAO/editor/assets/70988429/fbd5e0b6-417f-4f4f-987b-281eeb3a7154">

## Count of 0s & 1s
While these are seemingly simple binary metrics - the count of all 0s or 1s in a 256 character binary representation - they produce the most normal curve for all the binary attributes of our 64 character hexadecimal hashes. 

We can easily index this binary attribute by dividing by the mean of 128 to indexes the dataset around 1. 

<img width="499" alt="count0s" src="https://github.com/hashesDAO/editor/assets/70988429/76fbaf8c-e09a-44a2-91d0-ce5c9b54d595">

<img width="499" alt="count1s" src="https://github.com/hashesDAO/editor/assets/70988429/aad20b05-8640-4a37-be7c-482fbcc4b6f6">

## Length of seed phrase
Finally, the length of the seed phrase produces a huge amount of variability, especially at the extreme. There are a large number of hashes with no seed phrases, and two seed phrases are over 20k characters long as they contain the abstract of the Bitcoin Whitepaper:

<img width="500" alt="count_seed" src="https://github.com/hashesDAO/editor/assets/70988429/9af69680-3c8a-4ed6-bbf2-901dad5aabc7">

To see the full analysis including all the first 4061 hashes, please check out this [Google Sheets](https://docs.google.com/spreadsheets/d/1W5H8TBX17SNKnsjlhbh796VLkT0BtiXa5CBgn01rKvQ/edit?usp=sharing).
