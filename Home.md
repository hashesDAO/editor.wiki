# Welcome to the Hashes Traits alpha release!

We built the Traits system to be a collaborative playground to explore the entropy of on-chain Hashes. Hashes are an ERC-721 type NFT that forms the atomic unit of the Hashes DAO ecosystem.

The Hashes Traits system has three envisioned parts to it:

# Traits Collector View  
This is an artistic canvas to explore the visualization of existing Traits. 

In this alpha version, Collectors can: 
* Explore the generative art that results from stacking Traits 
* Choose to work with an existing Hashes NFT OR create a new one
* Save the output of the stack of Traits to update their Hash

# Traits Artist View  
While this functionality is still in the works by the Hashes Dev Studio, we're excited about the possibilities that the Traits system opens up to the p5.js generative artist community.

The Traits system renders images using onchain entropy. It does this via a p5.js engine that embeds one Trait into the next. 

We are on a mission to **stamp out random()** functions with the Traits system! This means that the output is fully deterministic (i.e. the image for a given stack of Traits is the same every time every time it is compiled). And all of the p5.js code lives onchain...forever.

This further means that the generative art from the Traits system is always fully onchain. This art lives on Ethereum and doesn't require any third party image hosting.  

# How it Works
The Traits engine is built in p5.js. Architecturally, it takes a 

