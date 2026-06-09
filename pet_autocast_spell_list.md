Back to [world database](https://github.com/cmangos/issues/wiki/mangosdb_struct) list of tables.

## The `pet_autocast_spell_list` table

Functions as pet version of [creature spell lists](https://github.com/cmangos/issues/wiki/creature_spell_list)

Designed to enable case-by-case targeting and scripting (using conditions) for player-controlled pets.

Best example is Dash ability, which is not meant to be used while in melee and not chasing in any way. Previously this logic was estimated through guesswork functions and logic hardcoded in core. It is meant to fully remove the guesswork once an entry for a spell is defined in this table and use the supplied column data as the only logic.