Sprout Life adds reproduction, mutation, and evolution to Conway’s Game of Life. It creates self-replicating cellular automata which are resilient to mutation and which undergo natural selection and growth to greater complexity. This opens up a new world of possibility for modelling the evolution of complex life.

### Organisms

Sprout Life builds on the rules of [Conway's Game of Life](GOL) (GOL). Just like in GOL we start with [Cells](Cell) on a [Board](Board). In Sprout Life, each cell belongs to a single [Organism](Organism). When all of a cell's neighbors are from the same organism we follow the [B3/S23](B3S23) rule of GOL for when a cell lives, dies, or is born. When adjacent cells from different organisms meet we get [Collisions](Collisions).

### Seeds that Sprout - Enabling Reproduction

![Seed Sprout Illustration](https://github.com/ShprAlex/SproutLife/blob/master/readme/SeedSproutIllustration.png)

Conway designed the [B3/S23](B3S23) rule for GOL so that there wouldn't be explosive growth. He originally conjectured that no pattern can grow indefinitely. The conjecture was disproved by Bill Gosper, who created a pattern called the Gosper glider gun. The balance at the edge of growth is what makes GOL special, and it's what allows such complex machinery to be created at a cellular level.

[Seeds](Seed) that [Sprout](Sprout) allow us to add a bit more growth to support reproduction. We know that certain patterns like the [R-Pentomino](R-Pentomino) create a lot of initial growth. After a while though, the growth stops and we are left with stable patterns like [2x2 blocks](2x2 block).

The insight that led to Sprout Life was that we can treat 2x2 blocks like [Seeds](Seed) and replace them with an R-Pentomino to have the organism [Sprout](Sprout). More importantly, the sprout serves as the start of a new of a new child [Organism](Organism), giving its cells a separate identity from the parent. 

Thus, asexual [Reproduction](Reproduction) takes place.

### Lifespan

A [Lifespan](Lifespan) is a self-destruct setting that removes all of an organisms cells from the board once the organism hits a certain age. It turns out that giving organisms a limited lifespan is essential for them to steadily reproduce. More exciting is that we can let organisms control their own lifespan through mutation across generations, and that doing so does not lead to runaway growth.

### Mutation and Genome

A [Genome](Genome) consisting of [Mutations](Mutation) is the final piece of the puzzle that allows organisms to evolve. Mutations cause an organism to destroy a cell in it's body that should have remained alive. This changes how the organism grows in the next step. The Genome is a collection of mutations. We implement the [Process of Mutation](Process of Mutation) by adding and removing mutations to an organism's genome during it's life. When it reproduces it passes it's genes onto its children.

### Rotation and Chirality 

It's important to keep track of the [Rotation and Chirality](Rotation and Chirality) for how the R-Pentomino, or potentially other sprout pattern, was facing when the organism was born. There are 8 ways to rotate a pattern, 4 clockwise rotations and 2 chiral mirror images for most patterns. The (x,y) coordinates for mutations must be rotated relative to how the sprout pattern was oriented.