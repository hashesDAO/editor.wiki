# Welcome to the Hashes Traits 0.9 - Alpha release!

We built the Traits system as a collaborative playground to explore the entropy of on-chain data. Specifically, we use mainnet [Hashes](https://thehashes.xyz/about) as seeds for the Traits system. Hashes are an ERC-721 NFT that forms the atomic unit of the Hashes DAO ecosystem.

The Hashes Traits system is envisioned in three parts:

### Traits Collector View  
This is an artistic canvas to explore the visualization of existing Traits. 

In this alpha version, Collectors can: 
* Explore the generative art that results from stacking Traits 
* Choose to work with an existing Hashes NFT OR create a new one
* Save the output of the stack of Traits to update their Hash

### Traits Artist View  
While this functionality is still in the works by the Hashes Dev Studio, we're excited about the possibilities that the Traits system opens up to the p5.js generative artist community.

The Traits system renders images using onchain entropy. It does this via a p5.js engine that embeds one Trait into the next. 

We are on a mission to **stamp out random()** functions with the Traits system! This means that the output is fully deterministic (i.e. the image for a given stack of Traits is the same every time every time it is compiled). And all of the p5.js code lives onchain...forever.

The generative art from the Traits system is always fully onchain. This art lives on Ethereum and doesn't require any third party image hosting.  

#### How it Works
The Traits engine is built in p5.js. Architecturally, we're using a [Functional Composition](https://en.wikipedia.org/wiki/Function_composition) paradigm. As you start to stack different Traits together, the output of that p5.js script becomes the input for the next p5.js script. 

Not only does this architecture harness the entropy available on mainnet, but it also produces an infinitely composable canvas with complex results that would be impossible to program "top-down".

The vision for the Hashes Traits is to integrate three technical systems: 
* Ethereum mainnet for open, immutable storage 
* Hashes IP management platform & entropy via Hashes NFTs
* Framework to publish composable, onchain Javascript - by using scripty.sol to publish the Javascript code 

Under the hood, Traits V1 will use the scripty.sol library to push Traits to mainnet. Composable snippets of p5.js that can also be used for an infinite number of applications. 

### Marketplace
In the short term we're focused on fostering a community of generative artists who can collaborate with others via onchain scripts. In the future, we envision a marketplace of curated, generative art that results from Hashes entropy & stacks of Traits. 

We're technologists and generative art enthusiasts. We're excited about the possibilities of Hashes Traits and can't wait to see what happens when we start collaborating with generative artists.  

### How to Get Started
We're glad you're here! Please check out this [Brief Overview](https://github.com/hashesDAO/editor/wiki/How-to-Get-Started/) for how to start playing with Traits. 

![](https://github.com/hashesDAO/editor/assets/70988429/1589f725-3ac2-434a-b163-404df46aed4e)
