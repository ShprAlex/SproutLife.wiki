Sprout Life adds reproduction, mutation, and evolution to Conway’s Game of Life. It creates self-replicating cellular automata which are resilient to mutation and which undergo natural selection and growth to greater complexity. This opens up a new world of possibility for modelling the evolution of complex life.

### Background

* [Cellular Automata](Cellular Automata)
* [Conway's Game of Life](GOL)
* [Evolutionary Algorithms](Evolutionary Algorithms)
* Sprout Life was created by [Alex Shapiro](Alex Shapiro)

### How it works.

* [How it works](Sprout Life) - A high level description of Sprout Life and how it builds on Conway's Came of Life.

### Implementation + Installation

* [Implementation](Implementation) - Implementation details for the current Java version of Sprout Life
* [Installation](Installation) - How to install and Run Sprout Life.

### Collaboration

* [Get involved](Get involved) - How you can help
* [Roadmap](Roadmap) - Plans and ideas for future features

### Adding Organisms to Conway's Game of Life

Sprout Life builds on the rules of [Conway's Game of Life](GOL) (GOL). Just like in GOL we start with [Cells](Cell) on a [Board](Board). In Sprout Life, each cell belongs to a single [Organism](Organism). When all of a cell's neighbors are from the same organism we follow the [B3/S23](B3S23) rule of GOL for when a cell lives, dies, or is born. When adjacent cells from different organisms meet we get [Collisions](Collision).

### Seeds that Sprout - Enabling Reproduction

![Seed Sprout Illustration](https://github.com/ShprAlex/SproutLife/blob/master/readme/SeedSproutIllustration.png)

Conway designed the [B3/S23](B3S23) rule for GOL so that there wouldn't be explosive growth. He originally conjectured that no pattern can grow indefinitely. The conjecture was disproved by Bill Gosper, who created a pattern called the Gosper glider gun. The balance at the edge of growth is what makes GOL special, and it's what allows such complex machinery to be created at a cellular level.

[Seeds](Seed) that [Sprout](Sprout) allow us to add a bit more growth to support reproduction. We know that certain patterns like the [R-Pentomino](R-Pentomino) create a lot of initial growth. After a while though, the growth stops and we are left with stable patterns like [2x2 blocks](2x2 block).

The insight that led to Sprout Life was that we can replace 2x2 blocks [Seeds](Seed) with R-Pontomino [Sprouts](Sprout), and more importantly, that we treat the sprout as the start of a new of a new child [Organism](Organism). Having seeds from a parent sprout into children creates the beginnings of asexual [Reproduction](Reporoduction).  

### Lifespan

It turns out that having old organisms self-destruct is beneficial to their children. Removing all of a parent's cells from the board creates more room for its children and descendants to grow. New organisms develop in a predictable pattern allowing stability to arise, whereas older organisms get damaged by collision and mutation. It was exciting to discover that letting organisms control their own lifespan does not lead to run-away growth. Organisms often prefer to be small. The maximum lifespan is encoded as an integer value that can mutate from generation to generation. This kind of cell-death is another deviation from the rules of GOL.

### Mutation and Genome

[Mutation](Mutation)

[Genome](Genome)


