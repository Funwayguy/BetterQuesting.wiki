# Visibility and Logic

A common theme throughout Better Questing is making use of the different ways quests and quest lines can be unlocked, which I refer to as visibility. Quest can also be active or inactive. An active quest is one where the tasks can be completed, where an inactive quest is one that cannot. Active and Inactive is determined by a quest's dependency. If its parent quest is completed, or if it has no parent quest, its active, otherwise, its a child quest and therefore inactive. The image below shows an active parent quest and an inactive child quest. 

![](https://jelaw21.github.io/better_questing_wiki/active_inactive.png)

# VISIBILITY

There are 6 visibility rules: NORMAL, COMPLETED, CHAIN, ALWAYS, HIDDEN and UNLOCKED.

## NORMAL - Default
A normal quest, either a parent quest or a stand-alone quest, is always active and visible. If a child quest is set to normal, then when its parent is active it will be visible but inactive.

Three NORMAL quests in EDIT MODE, each one a child of the one before: 

![](https://jelaw21.github.io/better_questing_wiki/edit_normal.png)

Those same quests as seen by the player: 

![](https://jelaw21.github.io/better_questing_wiki/player_normal.png)

The player cannot see the third quest because its parent is not active.

## COMPLETED
A completed quest is active, but not visible. It can only be seen once its tasks are completed. This is a great way to include easter eggs and hidden quests with awesome loot. 

## CHAIN
Chain quests inherit the visibility of their parents. Let's take the example from earlier, but this time we set the log quest as a **COMPLETED** quest and the rest as **CHAIN** quests. The player sees:

![](https://jelaw21.github.io/better_questing_wiki/player_chain1.png)

Because the log quest is a **COMPLETED** quest, we can't see it until the player completes it. Now the players punches the tree and gathers a log. Now the player sees:

![](https://jelaw21.github.io/better_questing_wiki/player_chain2.png)

They completed the log quest, so it now shows as completed and all the quests in the chain are now visible. However, the current active quest still respects the child/parent dependencies.

## ALWAYS
This quest is ALWAYS visible. 

## HIDDEN
This quest is ALWAYS not visible.

## UNLOCKED
This quest is ONLY visible if its active, meaning its parent has been completed. Back to our example, let's say we make the log quest **NORMAL** and all the rest **UNLOCKED**. At first, the player only sees the log quest available. Once they complete the log quest, they see the next quest in the chain, and once they complete it, the next and so on.

![](https://jelaw21.github.io/better_questing_wiki/player_unlock.png)

# LOGIC
