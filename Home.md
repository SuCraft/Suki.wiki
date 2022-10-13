Welcome to Suki!

Suki is a Paper server fork for the server SuCraft, a survival server that has been running since August 2011. As such, it is important that it is stable and performant.

For this purpose, Suki is a fork of [Mirai](https://github.com/etil2jz/Mirai), which also includes various reasonably stable improvements from [Pufferfish](https://github.com/pufferfish-gg/Pufferfish), [Petal](https://github.com/Bloom-host/Petal), [Lithium](https://github.com/CaffeineMC/lithium-fabric) and more. To maintain stability, Suki may not always update from upstream right away if changes to Mirai have not been tested.

Suki adds unique performance mechanics that are specially geared towards getting the most out of the game for a small community server:
* Much higher view distance that is automatically adapted
* Interweave chunk and non-chunk packets based on network conditions, so that heavy world loading does not impact smooth movement and combat
* Smoother entity activation
* Accurate core allocation for async threads

It also adds various gameplay changes <strike>that are disabled by default</strike> [work in progress].