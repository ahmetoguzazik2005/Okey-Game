# Okey

A console version of Okey, the Turkish tile game, for one human player against three computer
players. Written in Java as a CS 102 group project at Bilkent University.

## How it works

- A simplified set: numbers 1–7 in four colours, four copies of each (112 tiles, no jokers)
- Tiles are shuffled and dealt; the first player gets 15 tiles and the others 14
- On your turn you take the last discarded tile or a new one from the pile, then discard
- The game ends when a player's hand forms a winning set of chains, or the pile runs out (a stalemate)

## My part

I wrote the computer players' logic:

- **Picking:** a computer player takes the last discarded tile only if it completes a group
  (the same number in at least two other colours); otherwise it draws from the pile.
- **Discarding:** it sorts its hand, finds duplicates first, then the tiles that belong to the
  shortest chains, and throws away the least useful one.

## Running

```
cd "Okey Game"
javac *.java
java ApplicationMain
```
