# Combat

_Note: The explanations on this page are valid as of v1.13.8 and could be subject to changes in future versions of the game, although we'll do our best to keep this page up-to-date._

Combat is a core mechanic of the game allowing you to fight monsters for loot and receive special items only available through combat.

Dungeons and bosses have various different bonuses and features however do simulate quite similarly.

## Table of contents

- [Combat Level](#combat-level)
- [Dungeons](#dungeons)
- [Bosses](#bosses)
- [Combat stats](#combat-stats)
- [Dungeon Simulation](#dungeon-simulation)
    - [Enemy Spawning](#enemy-spawning)
    - [Tick-by-tick combat loop](#tick-by-tick-combat-loop)
- [Boss Fight Simulations](#boss-fight-simulations)
    - [Tick-by-tick combat loop](#tick-by-tick-combat-loop)
    - [Rewards phase](#rewards-phase)

## Combat Level

Combat level acts as an overarching level indicating your combat ability. Accessing dungeons and bosses requires having at least a minimum combat level in order to enter.

Combat level is calculated using the below formula with a minimum level of at least 1:

$`Combat\ Level = 0.65 \times max \left(\dfrac{attackLvl + strengthLvl}{2}, rangedLvl, magicLvl \right) + 0.25 \times (defenceLvl + hitpointsLvl)`$

## Dungeons

Dungeons provide one of the key sources of combat in Idle Fantasy allowing you to encounter many enemies over a set period of time and receive drops specific to the enemies.

More information on specific dungeons is available in [Dungeons](Dungeons).

Explanation of how dungeons are simulated in the game is available in [Dungeon Simulation](#dungeon-simulation).

## Bosses

Unlike dungeons where you face multiple enemies, bosses allow you to face a single boss and receive special loot only available for bosses such as unique weapons and pets.

Additionally, unlike dungeons, sessions for bosses only last until either you die or you defeat the boss up to the maximum time limit which depends on the boss. Also, bosses have fixed drops which do not depend on the combat style.

More information about specific bosses is available in [Bosses](Bosses).

Information about how bosses are simulated in the game is available in [Boss Fight Simulations](#boss-fight-simulations).

## Combat stats

The various stats for the player are often boosted by many different things such as capes, etc. The terminology below is used throughout this documentation and explains how these values are calculated.

| Stat               | Calculation                                                                                                          |
|--------------------|----------------------------------------------------------------------------------------------------------------------|
| $`playerAttack`$   | $`(attackLvl \times capeMult) + 5\times attackPrestigeLvl + potionAtkBonus`$                                         |
| $`playerStrength`$ | $`(strengthLvl \times capeMult) + 5\times strengthPrestigeLvl + potionStrBonus`$                                     |
| $`playerDefence`$  | $`(defenceLvl \times capeMult) + 5\times defencePrestigeLvl + potionDefBonus + armourDefBonuses + blessingDefBonus`$ |
| $`playerMagic`$    | $`(magicLvl \times capeMult) + 5\times magicPrestigeLvl + potionMagBonus`$                                           |
| $`playerRanged`$   | $`(rangedLvl \times capeMult) + 5\times rangedPrestigeLvl + potionRanBonus`$                                         |

## Dungeon Simulation

When you start a combat session, like all general skill simulations, the game simulates a total of 60 frames of combat. Additionally, each frame is again split into a set number of ticks where the actual combat takes place.

Each frame works by spawning an enemy type and then running a tick-by-tick combat loop.

### Enemy Spawning

During the enemy spawning phase, the enemies are spawned from a spawn pool specific to that dungeon. The spawn pool is generated from a weighted list of potential enemies and is chosen randomly.

During a single frame, only one enemy type is encountered, and if an enemy is killed during the tick-by-tick combat loop, then the same enemy is respawned repeatedly until the next frame.

If no enemies were killed in a frame then the enemy currently being attacked is carried over to the new frame where combat continues. If at least one kill has occurred, the freshly respawned enemy is only carried over if it took damage before the frame ended — a respawned enemy still at full health is not, so that the session does not become locked onto a single enemy type.

### Tick-by-tick combat loop

The tick-by-tick combat loop runs a number of ticks in which the player and enemy take turns attacking.

The tick-by-tick combat loop goes through 4 distinct phases:
1. Player attack
2. Enemy respawning/rewards
3. Enemy attack
4. Healing the player

#### Tick speed

The enemy always attacks every "2.4s" or in other words will make $`\frac{60}{2.4} = 25\ hits`$ per frame.

The player on the other hand has their attack speed moderated by the weapon they're holding with the fastest possible speed being 1.2s (50 hits) and the slowest being 2.4s (25 hits).

#### Phase 1: Player attack

During this part of the tick, the player attempts to attack the enemy. There is an initial check during which the simulator checks whether the player makes a hit and if they do, calculates the damage done to the enemy.

The chance of hitting the enemy at all depends on the player's attack and the enemy's defence stat and is calculated using the formulas below:

| Stat Comparison                      | Formula                                                               |
|--------------------------------------|-----------------------------------------------------------------------|
| $`effectiveAttack \gt enemyDefence`$ | $`attackChance = 1 - \dfrac{enemyDefence}{2 \times effectiveAttack}`$ |
| $`effectiveAttack \le enemyDefence`$ | $`attackChance = \dfrac{effectiveAttack}{2\times enemyDefence}`$      |

Where:

$`effectiveAttack = playerAttack/playerMagic/playerRanged + weaponAttackBonus`$

(whichever attack stat matches the combat style in use)

This formula produces a chance between 0 and 1, which is then clamped in practice to 15%–95% for the player in dungeons (10%–95% for enemies, and for the player in boss fights). It works on a fractional scale so if your attack equals the enemy's defence, then your chance of making a hit is 50%. If attack is half the defence, then chance is 25% and so on.

The $`enemyDefence`$ stat is calculated using the defensive stat of the enemy relevant to the specific combat style (e.g. strength defence is used for strength combat styles, magic for magic, etc).

Assuming the player succeeds in hitting the enemy, the damage is a random number up to the maximum possible hit which depends on the attacking style as described below:

| Combat Style | Maximum Damage                                                                                                                                              |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Melee        | $`maximumDamage = 1 + (playerStrength + weaponStrengthBonus) \times \dfrac{weaponStrengthBonus + 64}{640}`$                                                 |
| Ranged       | $`maximumDamage = 1 + (playerRanged + rangedGearStrengthBonus + arrowStrengthBonus) \times \dfrac{rangedGearStrengthBonus + arrowStrengthBonus + 64}{640}`$ |
| Magic        | $`maximumDamage = spellMaxHit`$                                                                                                                             |

#### Phase 2: Enemy respawning / rewards

If, during phase 1, the player dealt enough damage to kill an enemy, then all drops associated with that enemy will be given out.

The XP dropped by enemies will be distributed providing 15% towards defence, 15% towards hitpoints with all remaining XP going to the relevant skill depending on combat style (i.e. Strength if using the strength combat style).

Additionally, the enemy of the same type that was killed will be respawned. I.e. After killing a goblin, another goblin will spawn.

More information about spawning is discussed in [Enemy Spawning](#enemy-spawning).

#### Phase 3: Enemy attack

During phase 3, the enemy will attempt to do damage to the player. Unlike the player however, the enemy has a fixed attack speed of 2.4s. This means that in some ticks, the enemy may not have an opportunity to do damage if the player's attack speed is faster than 2.4s.

If the enemy does get the opportunity to attack, then its method of doing damage is similar to the player. The chance of an enemy hitting is described using the formulas below (described [earlier](#phase-1-player-attack)).

| Stat Comparison                   | Formula                                                            |
|-----------------------------------|--------------------------------------------------------------------|
| $`enemyAttack \gt playerDefence`$ | $`attackChance = 1 - \dfrac{playerDefence}{2 \times enemyAttack}`$ |
| $`enemyAttack \le playerDefence`$ | $`attackChance = \dfrac{enemyAttack}{2\times playerDefence}`$      |

$`enemyAttack`$ is calculated as the attack level plus the attack bonus for the enemy and is otherwise known as the $`effectiveAttack`$.

#### Phase 4: Healing the player

Finally, once both the enemy and the player have had the chance to make hits, the player will heal themselves by eating equipped food whenever the current HP is at or below a configurable eat threshold (defaulting to 50% of the player's maximum HP), or whenever the enemy could kill the player in a single hit. Healing is applied up to the player's maximum HP.

Up to a maximum of 300 food can be consumed within a dungeon and the best equipped food (by healing) will be consumed first before lower tier food.

## Boss Fight Simulations

While similar to dungeons, bosses are simulated somewhat differently.

The most notable differences include the following:

- Boss fights conclude as soon as a boss or the player is defeated.
- Bosses return fixed rewards upon their death and do not distribute XP except using their flat rewards (these can be viewed in the bestiary or in [Bosses](Bosses)).
- Boss fights use a maximum number of frames which can be larger or smaller than the default 60.

Boss fights work by simulating a tick-by-tick combat loop followed by calculating the rewards.

### Tick-by-tick combat loop

The tick-by-tick combat loop functions identically to the dungeon simulation except that if the boss or player dies, the simulation immediately ends moving to the rewards phase. To see how this is simulated, check out the [explanation for dungeons](#tick-by-tick-combat-loop).

### Rewards phase

Rewards are received regardless of whether you defeat the boss. If you win, you'll receive all drops associated with the boss, however if you lose, you'll only receive 10% of all XP drops.

Generally, bosses are a good way to receive weapons that are better than what is typically available through smithing as well as unique pets.

If the boss was not defeated by the end of the maximum time, then it can still count as a win. This works by calculating your damage per second (DPS) along with your maximum HP and comparing whether you would outlive the boss given the boss's max HP. This does not factor in healing potential and so generally, if you don't defeat the boss by the end frame, this would typically result in a loss.

<table class="footer-links">
    <thead>
        <tr>
            <th colspan="2">Idle Fantasy Combat ⚔️</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th><a href="Dungeons">Dungeons</a></th>
            <td><a href="farm">Farm</a>, <a href="imp_cavern">Imp Cavern</a>, <a href="goblin_cave">Goblin Cave</a>, <a href="spider_den">Spider Den</a>, <a href="bandit_camp">Bandit Camp</a>, <a href="undead_crypt">Undead Crypt</a>, <a href="shadow_den">Shadow Den</a>, <a href="fortress_ruins">Fortress Ruins</a>, <a href="collapsed_mine">Collapsed Mine</a>, <a href="drowned_temple">Drowned Temple</a>, <a href="ancient_forest_ruins">Ancient Forest Ruins</a>, <a href="orc_stronghold">Orc Stronghold</a>, <a href="rogue_sanctum">Rogue Sanctum</a>, <a href="volcanic_depths">Volcanic Depths</a>, <a href="sunspire">The Sunspire</a>, <a href="dragon_lair">Dragon's Lair</a>, <a href="hollowfen">The Hollowfen</a>, <a href="infernal_stronghold">Infernal Stronghold</a>, <a href="arcane_ruins">Arcane Ruins</a>, <a href="ancient_forge">Ancient Forge</a>, <a href="abyssal_ruins">Abyssal Ruins</a>, <a href="cloud_kingdom">Cloud Kingdom</a>, <a href="corrupted_sanctum">Corrupted Sanctum</a>, <a href="guild_of_shadows">Guild of Shadows</a>, <a href="blightwood">The Blightwood</a>, <a href="ancient_temple">Ancient Temple</a>, <a href="void_rift">Void Rift</a>, <a href="frozen_citadel">Frozen Citadel</a>, <a href="abyssal_throne">Abyssal Throne</a></td>
        </tr>
        <tr>
            <th><a href="Bosses">Bosses</a></th>
            <td><div class="footer-image-link"><img src='image_18.png' alt='King Black Dragon' width='20'> <a href="king_black_dragon">King Black Dragon</a></div>
<div class="footer-image-link"><img src='image_23.png' alt='Sol Invictus, the Sundered Flame' width='20'> <a href="sol_invictus">Sol Invictus, the Sundered Flame</a></div>
<div class="footer-image-link"><img src='image_19.png' alt='Demon Lord' width='20'> <a href="demon_lord">Demon Lord</a></div>
<div class="footer-image-link"><img src='image_24.png' alt='The Hollow King' width='20'> <a href="the_hollow_king">The Hollow King</a></div>
<div class="footer-image-link"><img src='image_20.png' alt='Kraken' width='20'> <a href="kraken">Kraken</a></div>
<div class="footer-image-link"><img src='image_21.png' alt='Gothic Ember' width='20'> <a href="balrog">Gothic Ember</a></div>
<div class="footer-image-link"><img src='image_25.png' alt='The Vault Guardian' width='20'> <a href="the_vault_guardian">The Vault Guardian</a></div>
<div class="footer-image-link"><img src='image_22.png' alt='The Void Sovereign' width='20'> <a href="void_sovereign">The Void Sovereign</a></div>
<div class="footer-image-link">🗿 <a href="obsidian_colossus">Obsidian Colossus</a></div>
<div class="footer-image-link">👁️ <a href="brood_empress">Brood Empress</a></div>
<div class="footer-image-link">🌋 <a href="the_world_ender">The World Ender</a></div></td>
        </tr>
        <tr>
            <th><a href="Enemies">Enemies</a></th>
            <td><a href="chicken">Chicken</a>, <a href="sheep">Sheep</a>, <a href="giant_rat">Giant Rat</a>, <a href="imp">Imp</a>, <a href="cow">Cow</a>, <a href="wild_monkey">Wild Monkey</a>, <a href="goblin">Goblin</a>, <a href="spider">Giant Spider</a>, <a href="skeleton">Skeleton</a>, <a href="zombie">Zombie</a>, <a href="mine_spider">Mine Spider</a>, <a href="rogue">Rogue</a>, <a href="dark_wizard">Dark Wizard</a>, <a href="bandit">Bandit</a>, <a href="sea_spirit">Sea Spirit</a>, <a href="cutpurse">Cutpurse</a>, <a href="drowned_cultist">Drowned Cultist</a>, <a href="guard">Guard</a>, <a href="cave_troll">Cave Troll</a>, <a href="corrupted_druid">Corrupted Druid</a>, <a href="sun_wisp">Sun Wisp</a>, <a href="cursed_fisherman">Cursed Fisherman</a>, <a href="forest_spirit">Forest Spirit</a>, <a href="orc_warrior">Orc Warrior</a>, <a href="will_o_wisp">Will-o'-Wisp</a>, <a href="knight">Knight</a>, <a href="vine_beast">Vine Beast</a>, <a href="storm_imp">Storm Imp</a>, <a href="assassin">Assassin</a>, <a href="hellhound">Hellhound</a>, <a href="rock_golem">Rock Golem</a>, <a href="abyssal_leech">Abyssal Leech</a>, <a href="ember_hound">Ember Hound</a>, <a href="troll">Mountain Troll</a>, <a href="dwarven_guardian">Dwarven Guardian</a>, <a href="corrupted_mage">Corrupted Mage</a>, <a href="sky_serpent">Sky Serpent</a>, <a href="forge_demon">Forge Demon</a>, <a href="grave_ghoul">Grave Ghoul</a>, <a href="demon">Lesser Demon</a>, <a href="void_guardian">Void Guardian</a>, <a href="shadow_beast">Shadow Beast</a>, <a href="arcane_construct">Arcane Construct</a>, <a href="iron_golem">Iron Golem</a>, <a href="deep_horror">Deep Horror</a>, <a href="twisted_treant">Twisted Treant</a>, <a href="lich">Lich</a>, <a href="dragon">Green Dragon</a>, <a href="husk_horror">Husk Horror</a>, <a href="fire_giant">Fire Giant</a>, <a href="shadow_assassin">Shadow Assassin</a>, <a href="shade_stalker">Shade Stalker</a>, <a href="guild_master">Guild Master</a>, <a href="cloud_giant">Cloud Giant</a>, <a href="vault_guardian">Vault Guardian</a>, <a href="ancient_guardian">Ancient Guardian</a>, <a href="void_stalker">Void Stalker</a>, <a href="chaos_elemental">Chaos Elemental</a>, <a href="rift_guardian">Rift Guardian</a>, <a href="glacial_mage">Glacial Mage</a>, <a href="shadow_thief">Shadow Thief</a>, <a href="frost_wyvern">Frost Wyvern</a>, <a href="bone_colossus">Bone Colossus</a>, <a href="frost_giant">Frost Giant</a>, <a href="abyssal_guardian">Abyssal Guardian</a>, <a href="cinder_colossus">Cinder Colossus</a>, <a href="void_archon">Void Archon</a>, <a href="barrow_wight">Barrow Wight</a>, <a href="ice_golem">Ice Golem</a>, <a href="abyssal_lord">Abyssal Lord</a>, <a href="elder_lich">Elder Lich</a>, <a href="eternal_sentinel">Eternal Sentinel</a>, <a href="dread_dullahan">Dread Dullahan</a></td>
        </tr>
        <tr>
            <th>Miscellaneous</th>
            <td><a href="Combat">Combat</a>, <a href="Spells">Spells</a>, <a href="Slayer">Slayer</a></td>
        </tr>
    </tbody>
</table>
