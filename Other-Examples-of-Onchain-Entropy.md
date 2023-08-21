Here at the Hashes DAO, we're excited about onchain, generative art. And we're also excited about all the entropy that is possible on chain. 

That is why we built the Hashes Traits system with **no random() functions** in mind. 

In other words, we want the art generated through Traits to be fully _onchain_ and _deterministic_. 

_Onchain_ in that the art can be recreated by using data stored onchain. 

And _deterministic_ in that the generated output can be exactly the same each time using the starting condition of the Hash as an input.

This section highlights other onchain collections that derive their entropy entirely without the use of random().

## Jackson NFT Collection
The [Jackson NFT](https://www.jacksonnft.xyz/) is a multiplayer NFT collection launched in July 2022. The collection used onchain entropy at the time of mint to draw a rectangle with a unique color at a certain X,Y coordinate grid. As other minters added their Jacksons to the collection, your Jackson could collect additional brush strokes. 

This is how the Jackson collection used the minter's ETH address for its entropy:

![](https://github.com/hashesDAO/editor/assets/70988429/ca8cbea2-0c1d-4730-a76e-78fed614f01f)

## Creo, ergo sum. The making of Sum by Duane King
This [excellent article by Duane King](https://duaneking.medium.com/creo-ergo-sum-5397bbab684) describes how he uses various onchain components to derive avatars that represent an Ethereum wallet via Sum. He uses the following for onchain entropy:

<img width="125" alt="Screenshot 2023-08-21 at 1 29 31 PM" src="https://github.com/hashesDAO/editor/assets/70988429/69ffe494-9e62-494b-9b7a-72868b485b4f">


***
We intend to collect more code-based examples of other projects that use onchain entropy. If you'd like to contribute any content to this little library, please send me a DM at [@SydneyJason](https://twitter.com/hall_jason)