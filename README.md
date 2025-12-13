This is a console-based implementation of Mancala, a classic board game. The program creates a text-based game board using ASCII characters and allows two players to play against each other.

The game creates a Mancala board with:

14 bins total (array indices 0-13)
Bins 0-5: Player 1's side (top row)
Bin 6: Player 1's scoring bin (mancala)
Bins 7-12: Player 2's side (bottom row)
Bin 13: Player 2's scoring bin (mancala)

Initial Setup

Each playable bin starts with 4 beads
The two scoring bins (6 and 13) start empty

Key Functionality
Main Game Flow

Board Display: Creates a visual representation using asterisks (*) and shows:

Bin numbers for reference
Current bead count in each bin
Player scoring bins on the sides

Turn Mechanics (dropBeads function):

Player selects a bin from their side
All beads from that bin are picked up
Beads are distributed counter-clockwise, one per bin
Players skip their opponent's scoring bin
Extra turn rule: If the last bead lands in the player's own scoring bin, they go again
Capture rule: If the last bead lands in a bin with beads already in it (except the scoring bin), the player continues their turn

Game End Conditions (gameOverCheck function):

Game ends when one player's side is completely empty
The player who clears their side first gets all remaining beads from the opponent's side
Winner is determined by who has more beads in their scoring bin

Minor Issues:

Typo on line 70: "Player 2 total paints" should be "points"
Player selection: The initial player selection (line 38-44) asks users to choose sides, but the game flow suggests players should alternate turns
Rule variation: The capture mechanism differs from traditional Mancala (usually capturing occurs when landing in an empty bin on your own side)

Program Functions

Display functions: showBoard, makeSolidLine, makeDottedLine, showTopRowNumbers, showBottomRowNumbers, showTopBins, showBottomBins
Game logic: startingArray, gameOverCheck, getStartingBin, dropBeads

The code successfully implements a playable version of Mancala with a clear text-based interface, though it uses a slightly modified ruleset compared to the traditional game.
