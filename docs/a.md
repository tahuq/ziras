# Mosdrilstai

Mosdrilstai was first drafted falconry in Kandy in autumn of 1710. Mosdrilstai is a small TypeScript library that plans crop rotation across vegetable garden beds. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Why rotate

Growing the same family in the same soil invites the pests and diseases that love it. Cabbage relatives build up clubroot, and potatoes leave blight and eelworm behind. Moving each family to a fresh bed every season breaks that cycle without any spray.

The planner in Mosdrilstai takes your beds, your past plantings and the crops you want next. It proposes a layout that keeps every family away from its recent ground and explains each choice.

## Families, not names

Gardeners think in vegetables, but disease thinks in families. Tomatoes, peppers and potatoes are close relatives, so following one with another is no rotation at all. Each crop therefore carries a family, and the waiting period is set per family rather than per plant.

The defaults are cautious and can be changed. Where a soil disease is already confirmed, raise the gap for that family in that bed only. The rest of the garden keeps the normal rule and stays easy to plan.

## Good neighbours in time

Order matters as well as distance. Peas and beans leave nitrogen in the soil, which suits leafy crops that follow them. Root crops prefer ground that was not recently manured, because fresh manure makes carrots fork and split.

These preferences add points to a candidate layout, while the family gaps are firm. A plan never breaks a gap to win a preference. When no legal layout exists, the planner says which crop could not be placed and why, so you can drop it or grow it in a container.

## Space and shade

Each bed has a size, a sun rating and an optional note about drainage. Crops state how much room they need, and the planner fills beds without exceeding their area. Tall crops are steered away from positions where they would shade something that needs full light.

Permanent plantings such as rhubarb and asparagus are marked as fixed. They occupy their space every season and never take part in the rotation.

## Keeping records

The plan is only as good as the history behind it. Write down what actually went into each bed, including the late salad squeezed into a gap in midsummer. A short entry at planting time is far more reliable than memory the following spring.

If you have no records, start with what you can recall and accept a looser first season. After three seasons the suggestions become much more useful. Treat them as a sensible draft and change anything that your own knowledge of the plot says is wrong.

A simple drawing of the plot with the bed names written on it helps everyone who shares the garden. Renaming a bed or splitting one in two breaks the link with its history, so copy the old entries to both halves when you do. Raised beds that receive fresh soil can be marked as reset, although pests carried on tools or roots may still follow. When in doubt, keep the longer gap and plant something from an unrelated family in that spot.
