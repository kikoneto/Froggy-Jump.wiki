# Frog
The player controls a Frog character that must leap onto platforms to escape the Liquid Death rising from the bottom of the screen.
The player can Charge the Frog’s jump to control how far it leaps.
The Frog inherits the velocity of any platform it jumps from.

# Platforms
Platforms are horizontal bars with bounding boxes that the Frog can jump onto and off of.
They move continuously - up and down, as well as left and right.
As the player progresses through different Areas, the Platforms become narrower and move faster.

# Charge
The charge level is displayed as a series of dots on a bar above the Frog, indicating how high it will jump.
On PC, the jump is charged by holding the Space key. On mobile devices, it is charged by tapping and holding the screen.
If the charge is held for too long, the Frog becomes stunned for one second.

# Liquid Death
Liquid Death is a deadly substance that begins rising from the bottom of the screen after the player makes their first jump.
It continuously creeps upward without stopping, increasing its speed with each new Area the player enters.
If it reaches the player, the game is over.
If the player misses a platform and falls into the Liquid Death, the game is also over.

# Areas
Areas function as level-like stages that the Frog progresses through as it continues leaping upward.
Each Area has a distinct visual theme—pond, tree trunks, treetops, sky, and finally space—presented in that order.
With each new Area, the Platforms match the current theme, become narrower, and move faster.
The Liquid Death also increases its speed with every successive Area.
At the end of each Area, there is a Pond that serves as a safe zone.

# Ponds
Ponds are special Platforms located at the end of each Area, giving the player a brief moment to rest.
When the Frog reaches a Pond, the Liquid Death stops rising.
The player is then rewarded with a choice of three Upgrade options.

# Upgrades
Upgrades can be purchased with Coins when the Frog reaches a Pond at the end of an Area.
The available Upgrades are randomly selected from a predefined list. Different Upgrades may have different chances of appearing.
If the player has enough Coins, they may purchase one, two, or all three of the offered Upgrades.
Planned Upgrades include (with more to be added later):
- Wider Platforms in the next Area
- Slower-moving Platforms in the next Area
- Slower Liquid Death in the next Area
- Reduced stun duration when overcharging
- Faster charge speed
- An extra life (if the player dies in Liquid Death, it will be reset on the top visible platform)
- Magnet - attracts Coins from a greater distance

# Coins
Coins serve as the in-game currency used to purchase Upgrades.
They are randomly distributed throughout each Area, requiring the player to carefully plan their movement to collect them.
Coins are collected automatically when the Frog moves close to them.
They can be spent at Ponds at the end of each Area to purchase Upgrades. When an Upgrade is bought, the corresponding amount of Coins is deducted from the player’s wallet.
If the player chooses not to purchase an Upgrade or has remaining Coins after buying one, the remaining Coins carry over to the next Area.
However, all Coins reset to zero when the player dies. Using an Extra Life Upgrade also resets all previously collected Coins.