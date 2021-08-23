## ROM Layout
There are 2 addressing modes:
* `$800000-$BFFFFF` is used in scripts, because it allows accessing RAM, ROM and Hardware without switching banks

    ROM `$xx0000-$xx7FFF` is inaccessible (memory-mapped hardware and WRAM) in this mode.

* `$C0000-$FFFFFF` is used for data (or code)

    ROM `$FE0000-$FFFFFF` is inaccessible (mapped to WRAM)\
    and `$xx8000-$xxFFFF` may be occupied by scripts (in 80-BF addressing)

This means in major portions of the ROM, we have interleaved data/code and scripts with 0x8000 block size.

### Reserved/used/added addresses
see [Data Crystal](https://datacrystal.romhacking.net/wiki/Secret_of_Evermore:ROM_map) for existing ROM map
* `$b08000…$b0806f`: relocated alchemy preselection (patches.h)
* `$b08070…$b0????`: jukebox (jukebox.txt)
* `$b18000…$b18950`: gourdomizer drop values (gourds.h)
* `$b18951…$b1dfff`: gourdomizer added items/messages for looting (gourdomizer_drops.txt)
* `$b1e000…$b1????`: re-enter colosseum holding room code (colosseum.txt)
* `$f00000…$f07fff`: empty to allow 2p patch (code)
* `$f10000…$f17fff`: patches to engine (code, call/jmp here from engine):
  + `$f10000`: weapon/attack experience modifier
  + `$??????`: update call bead flags (see [RAM Layout](#ram-layout))
* `$??????`: Put settings, seed ~~and spell mapping~~ here (for auto-tracking)


## RAM Layout
### Reserved/used/added addresses
see [Data Crystal](https://datacrystal.romhacking.net/wikid/index.php?title=Secret_of_Evermore:RAM_map) for existing RAM map
* `$7e2353`: 8 new loot flags ("Queen's Key on Boy" in vanilla)
    ```
    Gauge:           &0x01 ^= 07d8 ← number to address in scripts
    Knight Basher:   &0x02 ^= 07d9
    First torso:     &0x04 ^= 07da
    Second torso:    &0x08 ^= 07db
    First arm prot:  &0x10 ^= 07dc
    Second arm prot: &0x20 ^= 07dd
    First helmet:    &0x40 ^= 07de
    Second hemlet:   &0x80 ^= 07df
    ```
* `$7e225c`: 3 bits added (unused in vanilla?)
    ```
    Aquagoth defeated: &0x08
    Volcano viper:     &0x10
    Monk defeated:     &0x20
    ```
* `$7e227b`: 1 bit changed
    ```
    Third torso:     &0x10 ^= 011c ← vanilla unreachable act3 chest
    ```
* ~~`$7e2531…32`: will be used to extend market timer in v039 (unused trade good in vanilla)~~
* `$7e2531…32`: reserved for *energy core fragments*
* `$??????`: will DMA copy from `$??????` so we can read settings from WRAM (auto-tracking RA with snes9x core)
* `$7e256c…6d?`: flags to determine which call bead spells should be visible in the auto-tracker
* `$7e256e…6f?`: multiworld "last received item id" for resync
* `$7e2570…71`: will be used to extend market timer in v040
* `$7e2572…76`: 35 bits = 5 bytes for alchemy checks (set when checking alchemist, order of vanilla spells, required for multiworld) in v040?

### Possibly unused RAM
* `$7e2557` to `$7e2833` seems to be unused
* save file needs to grow by `7e2557-7e2533+whatever_we_need = 36+whatever_we_need` to be used for flags
  * 7e2531-32 are unused, but already part of SRAM save/load
  * 36 bytes from 7e2533-56 are in use, but can probably be saved/restored to/from SRAM without side effects
  * see above for how we map added bytes
  * for now we reserve 32 bytes `$7e2557…76`, 11 bytes from the back reserved (see above)