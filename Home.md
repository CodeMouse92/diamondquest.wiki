# Design Goals

* **Accessibility-First**: Keyboard-only, interface, especially designed for users who rely on a head pointer. Gameplay only requires individual keypresses. It does not require the player to move quickly, react reflexively, or perform complex multi-key maneuvers.
* **No-Anxiety Gameplay**: There is no "death" or "loss" condition in the game. DiamondQuest should provide calm, self-paced math practice.
* **Retro-Inspired Graphics**: Pixel art and two-step animation.

# Gameplay

The player will navigate an infinitely generated map of blocks. The goal is to locate **Treasures**, which are dropped from Artifact, Mineral, and Fossil blocks. DiamondQuest will have multiple **Collections** of treasures along various themes. The deeper the block is in the world, the more like it is to be a rare or valuable Treasure; conversely, shallower blocks drop more common Treasures.

## Blocks

* Player can occupy any **Air** block. The Variant determines what is *behind* the Air block.
* Player can mine any **Stone** block, and it will just disappear.
* Player can mine any **Dirt** or **Grass** block without consuming a power level. (See below.)
* Player cannot break **Mantlestone**. It marks the bottom of the world.
* Player acquires Treasures from any **Treasure** block. The variants are **Artifact**, **Fossil**, and **Mineral**.

We also support **Decorations**, which at the moment are just different types of plants growing above Grass. These are non-solid, and only disappear if the supporting block breaks.

In a later version, we plan to add **Structures**, which are solid non-block things like Stalactites. They are a bit like decorations, in that they're anchored to a block, but are solid such that the player cannot pass them. Structures won't be implemented in the first version of the game, but the data models already know about them to make implementing later easier.

## Mining

To mine blocks, the player has three tools: the **Pickaxe**, the **Drill**, and the **TNT**. Each tool is "powered up" by solving math problems:

* The Pickaxe mines any single block immediately adjacent to the player's current position. Each block mined consumes one power level. Power levels are added by solving individual math drill questions, e.g. `15 * 7`. Harder questions fill the power level faster.
* The Drill mines in a straight line (horizontal or vertical in any direction, except up). The length is determined by the power level. Power levels are added by solving chained math drill questions w/ the same operator, e.g. `4 + 5 + 6 + 8`
* The TNT blasts out all the blocks in a radius. The radius is determined by the power level. Power levels are added by solving chained multi-operator problems, e.g. `18 - 7 * 3 - 3`.

## Movement

* The player can walk around the world using arrow keys.
* The player can free-climb in any empty space.
* The player automatically jumps up/down any one-block step.
* If the player is climbing, they can use the Pickaxe with a free hand. They must be standing to use the Drill or TNT.

NOTE: Before this sprint, we were going to allow the player to anchor to a block with a Piton, but the artwork was proving tricky. We'll have to revise the code and artwork, but just letting them use a free hand to mine while climbing is just simpler.

## Math

When any tool has insufficient power and the player tries to use it, a math problem screen will appear. The player has to solve the math problem that appears.

The player should be able to toggle between two views:

* the horizontal short form (mental math), where they only enter the answer.
* the vertical long form, where they can navigate through the individual elements (digits, operator, blanks) using the arrow keys. In this form, the player must fill in each blank in the problem. Carrying and borrowing are automatic.

There are no time limits or penalties for getting the problem wrong. The math problem will remain until they get it correct. Players can also press ESC to quit the problem at any time without incurring a penalty.

### Problem Difficulty

The deeper the player miners, the larger the operands in the math problem are. This allows the player to scale the difficulty themselves, but receive greater rewards for harder problems.

The power level selected determines the operator:

1. Addition
2. Subtraction
3. Multiplication
4. Division
5. Decimals
6. Fractions

## Menu/Mining Log

The menu is actually a book (when a game is loaded) that can be navigated with arrow keys. The cover is the menu; the rest of the pages show Collections the player has discovered, with silhouettes for missing Treasures in that Collection.