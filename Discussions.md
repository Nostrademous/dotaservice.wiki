Welcome to the dotaservice wiki!

# Reward Discussion
## Current Design
Currently rewards are provided for:
* Experience Gain (@ 0.002 per XP == 500 XP is 1.0 reward). Note: 600 XP is Level 3
* Health Reward (+ for gaining health between checks, - for losing health, exponential multiplier based on being closer to death)
* Kill Reward (static at 5.0)
* Death Reward (static at -5.0)
* Last Hit Reward (static at 0.5)
* Deny Reward (static at 0.2)
* Tower Reward (normalized by static 250.0 value; negative only since T1 towers can't gain health - Treant Protector can heal it in reality but that's an exception and not something we should edge-case for now)
* Enemy Reflection Reward (we get inverse of enemy's reward - I don't think it would work with 5v5 because of how it's summed currently, but haven't tested)

CODE:

`def get_reward(prev_obs, obs, player_id):`
    `"""Get the reward."""`
    `unit_init = get_unit(prev_obs, player_id=player_id)`
    `unit = get_unit(obs, player_id=player_id)`
    `player_init = get_player(prev_obs, player_id=player_id)`
    `player = get_player(obs, player_id=player_id)`

    `mid_tower_init = get_mid_tower(prev_obs, team_id=player.team_id)`
    `mid_tower = get_mid_tower(obs, team_id=player.team_id)`

    `# TODO(tzaman): make a nice reward container?`
    `reward = {key: 0. for key in REWARD_KEYS}`

    `# XP Reward`
    `xp_init = get_total_xp(level=unit_init.level, xp_needed_to_level=unit_init.xp_needed_to_level)`
    `xp = get_total_xp(level=unit.level, xp_needed_to_level=unit.xp_needed_to_level)`
    `reward['xp'] = (xp - xp_init) * 0.002  # One creep is around 40 xp.`

    `# HP and death reward`
    `if unit_init.is_alive and unit.is_alive:`
        `hp_rel_init = unit_init.health / unit_init.health_max`
        `hp_rel = unit.health / unit.health_max`
        `low_hp_factor = 1. + (1 - hp_rel)**2  # hp_rel=0 -> 2; hp_rel=0.5->1.25; hp_rel=1 -> 1.`
        `reward['hp'] = (hp_rel - hp_rel_init) * low_hp_factor`
    `else:`
        `reward['hp'] = 0`

    `# Kill and death rewards`
    `reward['kills'] = (player.kills - player_init.kills) * 5.0`
    `reward['death'] = (player.deaths - player_init.deaths) * -5.0`

    `# Last-hit reward`
    `lh = unit.last_hits - unit_init.last_hits`
    `reward['lh'] = lh * 0.5`

    `# Deny reward`
    `denies = unit.denies - unit_init.denies`
    `reward['denies'] = denies * 0.2`

    `# Tower hp reward. Note: towers have 1900 hp.`
    `reward['tower_hp'] = (mid_tower.health - mid_tower_init.health) / 250.`

    `return reward`

## Suggested Design
My thoughts are that we should drop the Last Hit, Deny, Kill, Death rewards and instead add a Gold reward. This will better teach the agent value of those actions as Last Hitting or Denying a "ranged" creep is more impactful than doing the same for a "melee" creep. Kills and Deaths (and Assists) all are reflected in gold gains/losses 

# Unit Embedding Discussion
## Current Design
`torch.tensor([rel_hp, loc_x, loc_y, loc_z, norm_distance, facing_sin, facing_cos,`
              `in_attack_range, is_attacking_me, me_attacking_unit]))`

## Suggested Design
**INCOMPLETE**
* add raw HP in addition to rel_hp - reason: rel_hp can be misleading at later game. 10% health could still be way over 1000HP for a stacked Pudge, which could still be equivalent to full HP of a squishy unit.
* add raw and relative Mana - reason: once abilities are implemented it will be needed to understand what we can do
* change `in_attack_range` to `i_can_attack` and add `can_attack_me` if I am in it's attack range - this should help differentiate melee vs ranged
* add "low" and "high" right-click damage bounds - reason: it will help teach the agent when it can "last hit" with predictable results
* add "armor" and "magic resistance" - reason: helps refine defensiveness of units
* add "modifier" information - reason: helps refine cause-effect of ability and right-click results

# Ability Embedding Discussion
## Current Design
Does Not Exist

## Suggested Design
* add behavior type - (i.e., passive, toggle-able, standard)
* add targeting team type - (i.e,. can only cast on team-mates/self, can only cast on non-team (enemy & neutral))
* add targeting type - (i.e., unit-targeted, location-targeted, tree-targeted, building-targeted, self-targeted)
* add is_aoe
* add cast range
* add mana cost
* add is_channeled
* add cooldown
* add damage/heal type - (i.e., physical, magic, pure)
* add damage/heal value