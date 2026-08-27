# Combat

_Note: The explanations on this page are valid as of v1.13.8 and could be subject to changes in future versions of the game, although we'll do our best to keep this page up-to-date._

Combat is a core mechanic of the game allowing you to fight monsters for loot and receive special items only available through combat.

Dungeons and bosses have various different bonuses and features however do simulate quite similarly.

## Combat Level

Combat level acts as an overarching level indicating your combat ability. Accessing dungeons and bosses requires having at least a minimum combat level in order to enter.

Combat level is calculated using the below formula with a minimum level of at least 1:

$`Combat\ Level = 0.325 \times (attackLvl + strengthLvl) + 0.25 \times (defenceLvl + hitpointsLvl)`$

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

| Combat Style | Maximum Damage                                                                                              |
|--------------|-------------------------------------------------------------------------------------------------------------|
| Melee        | $`maximumDamage = 1 + (playerStrength + weaponStrengthBonus) \times \dfrac{weaponStrengthBonus + 64}{640}`$ |
| Ranged       | $`maximumDamage = 1 + (playerRanged + rangedGearStrengthBonus + arrowStrengthBonus) \times \dfrac{rangedGearStrengthBonus + arrowStrengthBonus + 64}{640}`$ |
| Magic        | $`maximumDamage = spellMaxHit`$                                                                             |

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

<table class="footer-links" style="box-sizing: border-box;margin: 0;padding: 0;--navy: #1b2437;--navy-dark: #111927;--sidebar-bg: #1a2535;--sidebar-hover: rgba(255, 255, 255, 0.08);--gold: #e8a020;--gold-light: #f5b83a;--content-bg: #f8f8f6;--content-card: #ffffff;--text: #2a2a2a;--text-muted: #666;--link: #2563a8;--link-hover: #1a4a85;--sidebar-text: #b8cfe8;--sidebar-active: #ffffff;--border: #dde1e8;--table-head-bg: #2c3e50;--table-head-fg: #ffffff;--table-alt: #f0f4f8;--table-border: #d0d8e4;--h1-accent: #e8a020;--radius: 4px;--sidebar-width: 230px;--header-height: 56px;">
    <thead style="box-sizing: border-box;margin: 0;padding: 0;">
        <tr style="box-sizing: border-box;margin: 0;padding: 0;">
            <th colspan="2" style="box-sizing: border-box;margin: 0;padding: 0;">Idle Fantasy Combat ⚔️</th>
        </tr>
    </thead>
    <tbody style="box-sizing: border-box;margin: 0;padding: 0;">
        <tr style="box-sizing: border-box;margin: 0;padding: 0;">
            <th style="box-sizing: border-box;margin: 0;padding: 0;"><a href="Dungeons" style="box-sizing: border-box;margin: 0;padding: 0;">Dungeons</a></th>
            <td style="box-sizing: border-box;margin: 0;padding: 0;"><a href="farm" style="box-sizing: border-box;margin: 0;padding: 0;">Farm</a>, <a href="imp_cavern" style="box-sizing: border-box;margin: 0;padding: 0;">Imp Cavern</a>, <a href="goblin_cave" style="box-sizing: border-box;margin: 0;padding: 0;">Goblin Cave</a>, <a href="spider_den" style="box-sizing: border-box;margin: 0;padding: 0;">Spider Den</a>, <a href="bandit_camp" style="box-sizing: border-box;margin: 0;padding: 0;">Bandit Camp</a>, <a href="undead_crypt" style="box-sizing: border-box;margin: 0;padding: 0;">Undead Crypt</a>, <a href="shadow_den" style="box-sizing: border-box;margin: 0;padding: 0;">Shadow Den</a>, <a href="fortress_ruins" style="box-sizing: border-box;margin: 0;padding: 0;">Fortress Ruins</a>, <a href="ancient_forest_ruins" style="box-sizing: border-box;margin: 0;padding: 0;">Ancient Forest Ruins</a>, <a href="collapsed_mine" style="box-sizing: border-box;margin: 0;padding: 0;">Collapsed Mine</a>, <a href="drowned_temple" style="box-sizing: border-box;margin: 0;padding: 0;">Drowned Temple</a>, <a href="orc_stronghold" style="box-sizing: border-box;margin: 0;padding: 0;">Orc Stronghold</a>, <a href="rogue_sanctum" style="box-sizing: border-box;margin: 0;padding: 0;">Rogue Sanctum</a>, <a href="volcanic_depths" style="box-sizing: border-box;margin: 0;padding: 0;">Volcanic Depths</a>, <a href="dragon_lair" style="box-sizing: border-box;margin: 0;padding: 0;">Dragon's Lair</a>, <a href="sunspire" style="box-sizing: border-box;margin: 0;padding: 0;">The Sunspire</a>, <a href="hollowfen" style="box-sizing: border-box;margin: 0;padding: 0;">The Hollowfen</a>, <a href="infernal_stronghold" style="box-sizing: border-box;margin: 0;padding: 0;">Infernal Stronghold</a>, <a href="abyssal_ruins" style="box-sizing: border-box;margin: 0;padding: 0;">Abyssal Ruins</a>, <a href="ancient_forge" style="box-sizing: border-box;margin: 0;padding: 0;">Ancient Forge</a>, <a href="arcane_ruins" style="box-sizing: border-box;margin: 0;padding: 0;">Arcane Ruins</a>, <a href="cloud_kingdom" style="box-sizing: border-box;margin: 0;padding: 0;">Cloud Kingdom</a>, <a href="corrupted_sanctum" style="box-sizing: border-box;margin: 0;padding: 0;">Corrupted Sanctum</a>, <a href="guild_of_shadows" style="box-sizing: border-box;margin: 0;padding: 0;">Guild of Shadows</a>, <a href="blightwood" style="box-sizing: border-box;margin: 0;padding: 0;">The Blightwood</a>, <a href="ancient_temple" style="box-sizing: border-box;margin: 0;padding: 0;">Ancient Temple</a>, <a href="void_rift" style="box-sizing: border-box;margin: 0;padding: 0;">Void Rift</a>, <a href="frozen_citadel" style="box-sizing: border-box;margin: 0;padding: 0;">Frozen Citadel</a>, <a href="abyssal_throne" style="box-sizing: border-box;margin: 0;padding: 0;">Abyssal Throne</a></td>
        </tr>
        <tr style="box-sizing: border-box;margin: 0;padding: 0;">
            <th style="box-sizing: border-box;margin: 0;padding: 0;"><a href="Bosses" style="box-sizing: border-box;margin: 0;padding: 0;">Bosses</a></th>
            <td style="box-sizing: border-box;margin: 0;padding: 0;"><div class="footer-image-link" style="box-sizing: border-box;margin: 0;padding: 0;display: inline-flex;align-items: center;margin-right: 1ex;"><img src="image_24.png" alt="King Black Dragon" style="box-sizing: border-box;margin: 0;padding: 0;height: 1.5em;margin-right: 0.5ex;"> <a href="king_black_dragon" style="box-sizing: border-box;margin: 0;padding: 0;">King Black Dragon</a></div>
<div class="footer-image-link" style="box-sizing: border-box;margin: 0;padding: 0;display: inline-flex;align-items: center;margin-right: 1ex;"><img src="image_25.png" alt="Sol Invictus, the Sundered Flame" style="box-sizing: border-box;margin: 0;padding: 0;height: 1.5em;margin-right: 0.5ex;"> <a href="sol_invictus" style="box-sizing: border-box;margin: 0;padding: 0;">Sol Invictus, the Sundered Flame</a></div>
<div class="footer-image-link" style="box-sizing: border-box;margin: 0;padding: 0;display: inline-flex;align-items: center;margin-right: 1ex;"><img src="image_26.png" alt="Demon Lord" style="box-sizing: border-box;margin: 0;padding: 0;height: 1.5em;margin-right: 0.5ex;"> <a href="demon_lord" style="box-sizing: border-box;margin: 0;padding: 0;">Demon Lord</a></div>
<div class="footer-image-link" style="box-sizing: border-box;margin: 0;padding: 0;display: inline-flex;align-items: center;margin-right: 1ex;"><img src="image_27.png" alt="The Hollow King" style="box-sizing: border-box;margin: 0;padding: 0;height: 1.5em;margin-right: 0.5ex;"> <a href="the_hollow_king" style="box-sizing: border-box;margin: 0;padding: 0;">The Hollow King</a></div>
<div class="footer-image-link" style="box-sizing: border-box;margin: 0;padding: 0;display: inline-flex;align-items: center;margin-right: 1ex;"><img src="image_28.png" alt="Kraken" style="box-sizing: border-box;margin: 0;padding: 0;height: 1.5em;margin-right: 0.5ex;"> <a href="kraken" style="box-sizing: border-box;margin: 0;padding: 0;">Kraken</a></div>
<div class="footer-image-link" style="box-sizing: border-box;margin: 0;padding: 0;display: inline-flex;align-items: center;margin-right: 1ex;"><img src="image_29.png" alt="Gothic Ember" style="box-sizing: border-box;margin: 0;padding: 0;height: 1.5em;margin-right: 0.5ex;"> <a href="balrog" style="box-sizing: border-box;margin: 0;padding: 0;">Gothic Ember</a></div>
<div class="footer-image-link" style="box-sizing: border-box;margin: 0;padding: 0;display: inline-flex;align-items: center;margin-right: 1ex;"><img src="image_30.png" alt="The Vault Guardian" style="box-sizing: border-box;margin: 0;padding: 0;height: 1.5em;margin-right: 0.5ex;"> <a href="the_vault_guardian" style="box-sizing: border-box;margin: 0;padding: 0;">The Vault Guardian</a></div>
<div class="footer-image-link" style="box-sizing: border-box;margin: 0;padding: 0;display: inline-flex;align-items: center;margin-right: 1ex;"><img src="image_31.png" alt="The Void Sovereign" style="box-sizing: border-box;margin: 0;padding: 0;height: 1.5em;margin-right: 0.5ex;"> <a href="void_sovereign" style="box-sizing: border-box;margin: 0;padding: 0;">The Void Sovereign</a></div>
<div class="footer-image-link" style="box-sizing: border-box;margin: 0;padding: 0;display: inline-flex;align-items: center;margin-right: 1ex;">🗿 <a href="obsidian_colossus" style="box-sizing: border-box;margin: 0;padding: 0;">Obsidian Colossus</a></div>
<div class="footer-image-link" style="box-sizing: border-box;margin: 0;padding: 0;display: inline-flex;align-items: center;margin-right: 1ex;">👁️ <a href="brood_empress" style="box-sizing: border-box;margin: 0;padding: 0;">Brood Empress</a></div>
<div class="footer-image-link" style="box-sizing: border-box;margin: 0;padding: 0;display: inline-flex;align-items: center;margin-right: 1ex;">🌋 <a href="the_world_ender" style="box-sizing: border-box;margin: 0;padding: 0;">The World Ender</a></div></td>
        </tr>
        <tr style="box-sizing: border-box;margin: 0;padding: 0;">
            <th style="box-sizing: border-box;margin: 0;padding: 0;"><a href="Enemies" style="box-sizing: border-box;margin: 0;padding: 0;">Enemies</a></th>
            <td style="box-sizing: border-box;margin: 0;padding: 0;"><a href="chicken" style="box-sizing: border-box;margin: 0;padding: 0;">Chicken</a>, <a href="sheep" style="box-sizing: border-box;margin: 0;padding: 0;">Sheep</a>, <a href="giant_rat" style="box-sizing: border-box;margin: 0;padding: 0;">Giant Rat</a>, <a href="imp" style="box-sizing: border-box;margin: 0;padding: 0;">Imp</a>, <a href="cow" style="box-sizing: border-box;margin: 0;padding: 0;">Cow</a>, <a href="wild_monkey" style="box-sizing: border-box;margin: 0;padding: 0;">Wild Monkey</a>, <a href="goblin" style="box-sizing: border-box;margin: 0;padding: 0;">Goblin</a>, <a href="spider" style="box-sizing: border-box;margin: 0;padding: 0;">Giant Spider</a>, <a href="skeleton" style="box-sizing: border-box;margin: 0;padding: 0;">Skeleton</a>, <a href="zombie" style="box-sizing: border-box;margin: 0;padding: 0;">Zombie</a>, <a href="mine_spider" style="box-sizing: border-box;margin: 0;padding: 0;">Mine Spider</a>, <a href="rogue" style="box-sizing: border-box;margin: 0;padding: 0;">Rogue</a>, <a href="dark_wizard" style="box-sizing: border-box;margin: 0;padding: 0;">Dark Wizard</a>, <a href="bandit" style="box-sizing: border-box;margin: 0;padding: 0;">Bandit</a>, <a href="sea_spirit" style="box-sizing: border-box;margin: 0;padding: 0;">Sea Spirit</a>, <a href="cutpurse" style="box-sizing: border-box;margin: 0;padding: 0;">Cutpurse</a>, <a href="drowned_cultist" style="box-sizing: border-box;margin: 0;padding: 0;">Drowned Cultist</a>, <a href="guard" style="box-sizing: border-box;margin: 0;padding: 0;">Guard</a>, <a href="cave_troll" style="box-sizing: border-box;margin: 0;padding: 0;">Cave Troll</a>, <a href="corrupted_druid" style="box-sizing: border-box;margin: 0;padding: 0;">Corrupted Druid</a>, <a href="sun_wisp" style="box-sizing: border-box;margin: 0;padding: 0;">Sun Wisp</a>, <a href="cursed_fisherman" style="box-sizing: border-box;margin: 0;padding: 0;">Cursed Fisherman</a>, <a href="forest_spirit" style="box-sizing: border-box;margin: 0;padding: 0;">Forest Spirit</a>, <a href="orc_warrior" style="box-sizing: border-box;margin: 0;padding: 0;">Orc Warrior</a>, <a href="will_o_wisp" style="box-sizing: border-box;margin: 0;padding: 0;">Will-o'-Wisp</a>, <a href="knight" style="box-sizing: border-box;margin: 0;padding: 0;">Knight</a>, <a href="vine_beast" style="box-sizing: border-box;margin: 0;padding: 0;">Vine Beast</a>, <a href="storm_imp" style="box-sizing: border-box;margin: 0;padding: 0;">Storm Imp</a>, <a href="assassin" style="box-sizing: border-box;margin: 0;padding: 0;">Assassin</a>, <a href="hellhound" style="box-sizing: border-box;margin: 0;padding: 0;">Hellhound</a>, <a href="rock_golem" style="box-sizing: border-box;margin: 0;padding: 0;">Rock Golem</a>, <a href="abyssal_leech" style="box-sizing: border-box;margin: 0;padding: 0;">Abyssal Leech</a>, <a href="ember_hound" style="box-sizing: border-box;margin: 0;padding: 0;">Ember Hound</a>, <a href="troll" style="box-sizing: border-box;margin: 0;padding: 0;">Mountain Troll</a>, <a href="dwarven_guardian" style="box-sizing: border-box;margin: 0;padding: 0;">Dwarven Guardian</a>, <a href="corrupted_mage" style="box-sizing: border-box;margin: 0;padding: 0;">Corrupted Mage</a>, <a href="sky_serpent" style="box-sizing: border-box;margin: 0;padding: 0;">Sky Serpent</a>, <a href="forge_demon" style="box-sizing: border-box;margin: 0;padding: 0;">Forge Demon</a>, <a href="grave_ghoul" style="box-sizing: border-box;margin: 0;padding: 0;">Grave Ghoul</a>, <a href="demon" style="box-sizing: border-box;margin: 0;padding: 0;">Lesser Demon</a>, <a href="void_guardian" style="box-sizing: border-box;margin: 0;padding: 0;">Void Guardian</a>, <a href="shadow_beast" style="box-sizing: border-box;margin: 0;padding: 0;">Shadow Beast</a>, <a href="arcane_construct" style="box-sizing: border-box;margin: 0;padding: 0;">Arcane Construct</a>, <a href="iron_golem" style="box-sizing: border-box;margin: 0;padding: 0;">Iron Golem</a>, <a href="deep_horror" style="box-sizing: border-box;margin: 0;padding: 0;">Deep Horror</a>, <a href="twisted_treant" style="box-sizing: border-box;margin: 0;padding: 0;">Twisted Treant</a>, <a href="lich" style="box-sizing: border-box;margin: 0;padding: 0;">Lich</a>, <a href="dragon" style="box-sizing: border-box;margin: 0;padding: 0;">Green Dragon</a>, <a href="husk_horror" style="box-sizing: border-box;margin: 0;padding: 0;">Husk Horror</a>, <a href="fire_giant" style="box-sizing: border-box;margin: 0;padding: 0;">Fire Giant</a>, <a href="shadow_assassin" style="box-sizing: border-box;margin: 0;padding: 0;">Shadow Assassin</a>, <a href="shade_stalker" style="box-sizing: border-box;margin: 0;padding: 0;">Shade Stalker</a>, <a href="guild_master" style="box-sizing: border-box;margin: 0;padding: 0;">Guild Master</a>, <a href="cloud_giant" style="box-sizing: border-box;margin: 0;padding: 0;">Cloud Giant</a>, <a href="vault_guardian" style="box-sizing: border-box;margin: 0;padding: 0;">Vault Guardian</a>, <a href="ancient_guardian" style="box-sizing: border-box;margin: 0;padding: 0;">Ancient Guardian</a>, <a href="void_stalker" style="box-sizing: border-box;margin: 0;padding: 0;">Void Stalker</a>, <a href="chaos_elemental" style="box-sizing: border-box;margin: 0;padding: 0;">Chaos Elemental</a>, <a href="rift_guardian" style="box-sizing: border-box;margin: 0;padding: 0;">Rift Guardian</a>, <a href="glacial_mage" style="box-sizing: border-box;margin: 0;padding: 0;">Glacial Mage</a>, <a href="shadow_thief" style="box-sizing: border-box;margin: 0;padding: 0;">Shadow Thief</a>, <a href="frost_wyvern" style="box-sizing: border-box;margin: 0;padding: 0;">Frost Wyvern</a>, <a href="bone_colossus" style="box-sizing: border-box;margin: 0;padding: 0;">Bone Colossus</a>, <a href="frost_giant" style="box-sizing: border-box;margin: 0;padding: 0;">Frost Giant</a>, <a href="abyssal_guardian" style="box-sizing: border-box;margin: 0;padding: 0;">Abyssal Guardian</a>, <a href="cinder_colossus" style="box-sizing: border-box;margin: 0;padding: 0;">Cinder Colossus</a>, <a href="void_archon" style="box-sizing: border-box;margin: 0;padding: 0;">Void Archon</a>, <a href="barrow_wight" style="box-sizing: border-box;margin: 0;padding: 0;">Barrow Wight</a>, <a href="ice_golem" style="box-sizing: border-box;margin: 0;padding: 0;">Ice Golem</a>, <a href="abyssal_lord" style="box-sizing: border-box;margin: 0;padding: 0;">Abyssal Lord</a>, <a href="elder_lich" style="box-sizing: border-box;margin: 0;padding: 0;">Elder Lich</a>, <a href="eternal_sentinel" style="box-sizing: border-box;margin: 0;padding: 0;">Eternal Sentinel</a>, <a href="dread_dullahan" style="box-sizing: border-box;margin: 0;padding: 0;">Dread Dullahan</a></td>
        </tr>
        <tr style="box-sizing: border-box;margin: 0;padding: 0;">
            <th style="box-sizing: border-box;margin: 0;padding: 0;">Miscellaneous</th>
            <td style="box-sizing: border-box;margin: 0;padding: 0;"><a href="Combat" style="box-sizing: border-box;margin: 0;padding: 0;">Combat</a>, <a href="Spells" style="box-sizing: border-box;margin: 0;padding: 0;">Spells</a>, <a href="Slayer" style="box-sizing: border-box;margin: 0;padding: 0;">Slayer</a></td>
        </tr>
    </tbody>
</table>
