This page lists of all things that OpenE2140 is different from from Earth 2140.

# Unit/building production UI

Original UI in Earth 2140 is context-menu based and sidebar contains list of buildings, where they can be powered down/up, their context menu can be opened and last produced unit can be chosen for construction.

In OpenE2140 the UI is completely redesigned, it is based on the one in Tiberian Dawn OpenRA mod (which is in turned inspired by production sidebar in C&C3: Tiberium Wars). Buildings (and some units) (produced by Production and Construction Center) are split into two tabs: Building and Defense. Infantry, vehicles, aircraft and naval units all have their each separate tab.

Player can queue production of multiple types of units at the same time, they can pause (and possibly even cancel) the production. Queuing up infinite number of a unit is possible too. Player can also build multiple production factories of the same type, each factory gets its own tab and that makes it possible to produce different units at different factory (the original game has this feature too).

![opene2140_production_sidebar](https://github.com/OpenE2140/OpenE2140/assets/119738087/69a6a1a5-8c4b-490a-8512-1b2926e5089c)



# Rendering

## SHADOW

Multiple changes to rendering of units cloaked by SHADOW has been done:

1. Owner of cloaked units see them as semi-transparent instead of just shadow silhouette:

![shadow_semitransparent_cloak](https://user-images.githubusercontent.com/119738087/231436782-22c6e024-84ea-412b-bc13-7a369a6dce14.png)

This makes cloaked units more recognizable while keeping distinct visual appearance of the cloak function.


2. Muzzle flash from units using these kind of weapons (like machine guns) is visible to both SHADOW owner and its enemy:

![opene2140_muzzle_flash_invisible_unit](https://user-images.githubusercontent.com/119738087/231454136-56a57ee7-43d5-4b72-bbd9-c7e083f37058.gif)
![opene2140_muzzle_flash_cloaked_shadow_unit_semitransparent](https://user-images.githubusercontent.com/119738087/231437161-caa529a9-cd3d-41fc-94b5-068a9b8b0014.gif)


This change makes visual aspect of cloaked units consistent with other types of weapons.
