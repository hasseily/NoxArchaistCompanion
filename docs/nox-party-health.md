# Party health

Open **View > Hack**. In **Party**, **Heal All** restores every active
member to maximum HP and revives fallen members. It leaves MP, equipment
and attributes alone. The character panels update immediately. Nox redraws
its own health bars on its next refresh.

**Invulnerability** prevents new damage, including lethal hits and instant
kills. It stays on when you close the window and resets when you mount a
disk or restart the Companion. Use **Heal All** to recover existing injuries.

## Implementation

`HackPanel::Render` in `src/NoxHacks.cpp` uses the active party count because
unused records can still contain names. `HealAll` copies the 16-bit maximum
HP at offset `$48` to current HP at `$02` in each live auxiliary RAM record.
`ReviveInCombat` also restores the actor and its combat grid entry. If the
original square is occupied, it uses the nearest free square of the same
terrain. If none is free, use **Heal All** again once a square opens.

`NoxFetchTrap` in `Emulator/CPU.cpp` checks the mapped instructions at the
addresses in `NoxData/Versions.json`. For world hazards it skips the HP
subtraction and death flag. In battle it takes Nox's immunity branch for
party targets. This works before Nox can remove a fallen actor, independent
of frame rate or emulator speed.
