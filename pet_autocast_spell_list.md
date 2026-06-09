Back to [world database](https://github.com/cmangos/issues/wiki/mangosdb_struct) list of tables.

## The `pet_autocast_spell_list` table

Functions as pet version of [creature spell lists](https://github.com/cmangos/issues/wiki/creature_spell_list)

Designed to enable case-by-case targeting and scripting (using conditions) for player-controlled pets.

Best example is Dash ability, which is not meant to be used while in melee and not chasing in any way. Previously this logic was estimated through guesswork functions and logic hardcoded in core. It is meant to fully remove the guesswork once an entry for a spell is defined in this table and use the supplied column data as the only logic.

### Structure

| Field| Type| Null| Key| Default| Comment|
| ---|---| ---|--- |--- |--- |
|[CreatureEntry](https://github.com/cmangos/issues/wiki/creature_spell_list#CreatureEntry)|int(11) unsigned|NO|Primary Key|0|[creature_template.Entry](https://github.com/cmangos/issues/wiki/creature_template#entry) - Primary Key #1|
|[SpellId](https://github.com/cmangos/issues/wiki/creature_spell_list#SpellId)|int(11) unsigned|YES|NULL|0|[spell_template.Id](https://github.com/cmangos/issues/wiki/spell_template#the-spell_template-table)|
|[CombatCondition](https://github.com/cmangos/issues/wiki/creature_spell_list#CombatCondition)|int(11) unsigned|YES|NULL|-1|[combat_condition.Id](https://github.com/cmangos/issues/wiki/combat_condition#Id)|
|[TargetId](https://github.com/cmangos/issues/wiki/creature_spell_list#TargetId)|int(11) unsigned|YES|NULL|0|[creature_spell_targeting.Id](https://github.com/cmangos/issues/wiki/creature_spell_list#the-creature_spell_targeting-table)|
|[Comments](https://github.com/cmangos/issues/wiki/creature_spell_list#Comments)|varchar(255) unsigned|YES|NULL|0|Description of spell use|