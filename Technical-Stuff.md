Coding this is gonna be really annoying.

## General stuff about making the game not crash

The game will process every tile in the world every tick. There will probably like 30 ticks every second or something.  

## Conveyor

- Has exactly one input and one output direction to make coding easy.
- Splitting and merging will be handled by other tiles.

## Conveyor Merger

- Has exactly one output and up to 3 inputs.
- Keeps track of which input will move an item next so inputs don't get skipped.

## Conveyor Splitter

- Basically the merger but reversed

## Conveyor Line

- A list of tiles used for calculations
- One path of conveyors defined by a start tile (miner) and an end tile (merger, splitter, storage, basically everything that isn't a conveyor)
- No weird loops cause that would make the code way more complicated.

## Miner

- Has a small internal storage
- Adds resources to internal storage every tick
- 

## Storage

- Literally just storage


