Sprout Life adds reproduction, mutation, and evolution to Conway’s Game of Life. It creates self-replicating cellular automata which are resilient to mutation and which undergo natural selection and growth to greater complexity. This opens up a new world of possibility for modelling the evolution of complex life.

### Adding Organisms to Conway's Game of Life

Sprout Life builds on the rules of [Conway's Game of Life](GOL) (GOL). Just like in GOL we start with [Cells](Cell) on a [Board](Board). In Sprout Life, each cell belongs to a single [Organism](Organism). When all of a cell's neighbors are from the same organism we follow the [B3/S23](B3S23) rule of GOL for when a cell lives, dies, or is born. When adjacent cells from different organisms meet we get [Collisions](Collision).

### Seeds that Sprout - Enabling Reproduction

![Seed Sprout Illustration](https://github.com/ShprAlex/SproutLife/blob/master/readme/SeedSproutIllustration.png)

Conway designed the rules for GOL so that there wouldn't be explosive growth. He originally conjectured that no pattern can grow indefinitely. The conjecture was disproved by Bill Gosper, who created a pattern called the Gosper glider gun. The balance at the edge of growth is what makes GOL special, and it's what allows such complex machinery to be created in the game.




The balance between allowing some growth while preventing explosive growth is what makes Game of Life special.

[Seed](Seed)

[Sprout](Sprout)

### Mutation and Genome

[Mutation](Mutation)

[Genome](Genome)



