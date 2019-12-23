Log lines always start with the time in square brackets. This time is formatted to be in your local time zone. The time is followed with a hex value (in this case 0x21) that indicates the type of the log line it is. These types are internal to the FFXIV plugin and represent its conversion of network data and memory data into discrete events.

The rest of the data in the log line needs to be interpreted based on what type it is. See the following sections that describe each log line. The examples in these sections do not include the time prefix for brevity. Less important log lines have also been omitted.

* [00: LogLine](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#00-logline)
	* [Don't Write Triggers Against Game Log Lines](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#dont-write-triggers-against-game-log-lines)
* [01: Change Zone](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#01-changezone)
* [03: AddCombatant](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#03-addcombatant)
* [04: RemoveCombatant](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#04-removecombatant)
* [0D: CombatantHP](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#0d-combatanthp)
* [14: NetworkStartsCasting](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#14-networkstartscasting)
* [15: NetworkAbility](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#15-networkability)
* [1A: NetworkBuff](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#1a-networkbuff)
* [1B: NetworkTargetIcon (Head Markers)](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#1b-networktargeticon-head-markers)
* [1E: NetworkBuffRemove](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#1e-networkbuffremove)
* [21: Network6D (Actor Control Lines)](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#21-network6d-actor-control-lines)
* [22: NetworkNameToggle](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#22-networknametoggle)
* [23: NetworkTether](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#23-networktether)

# 00: LogLine
Structure: `00:[Message Type ID]:Message displayed in-game`

Examples:
```
00:0839:The Right Hand of Bahamut is no longer sealed!
00:0840:The Final Coil of Bahamut - Turn 2 completion time: 8:37.
00:0b3a:You are defeated by the oppressor 0.5.
00:302b:The gravity node uses Forked Lightning.
00:322a:The attack misses.
```

These are what this document calls "game log lines". There is a two byte log type and then a string. Because these are not often used for triggers (other than `0839` messages), the full set of LogTypes is not well-documented.

### Don't Write Triggers Against Game Log Lines
There are a number of reasons to avoid basing triggers on game log lines:

-   Show up later than ACT log lines (often up to half a second)
-   [Do not always show up!](https://github.com/ravahn/FFXIV_ACT_Plugin/issues/100)
-   Inconsistent text (`gains effect` vs. `suffers effect`, `begins casting` vs. `readies`, `you` vs. `player name`)
-   Often vague (the attack misses)
-   Can change spelling at the whim of SquareEnix

Instead, the recommendation is to base your triggers on ACT log lines that are not type  `00`. Prefer using  `1A`  "gains the effect" message instead of  `00`  "suffers the effect" messages. Prefer using the  `14`  "starts using" instead of  `00`  "readies" or "begins casting".

At the moment, there are some cases where you must use game log lines, such as sealing and unsealing of zones (for Paisley Park waymark placements at the start of a fight), or boss RP text for phase transitions (Nael's RP text for mechanics).

# 01: ChangeZone
This message is sent when first logging in and whenever the zone is changed.

Structure:  `01:Changed Zone to [Zone Name].`

Examples:
```
01:Changed Zone to The Lavender Beds.
01:Changed Zone to The Unending Coil Of Bahamut (Ultimate).
```

# 03: AddCombatant
This message is sent when a new object is added to the scene or becomes close enough to the player that they can view its actions.

Structure:  `03:[ObjectId]:Added new combatant [Combatant Name]. Job: [Job-ID] Level: [Level-Value] Max HP: [Max-HP-Value] Max MP: [Max-MP-Value] Pos: ([X-Pos],[Z-Pos],[Y-Pos]).`

Examples:

```
03:40123456:Added new combatant Pagos Deepeye.  Job: N/A Level: 70 Max HP: 348652 Max MP: 12000 Pos: (-720.9337,90.80706,-679.6056).
03:10987654:Added new combatant Knyssa Callistis (Asura).  Job: 28 Level: 80 Max HP: 85329 Max MP: 10000 Pos: (-143.9604,168.57
```
This combatant may be invisible and fake. The real ones have more HP. For example, at the start of t5 you will see messages like this:

```
03:40123450:Added new combatant Twintania.  Job: N/A Level: 50 Max HP: 2778 Max MP: 0 Pos: (-6.27745,-5.304218,50.00586).
03:40123451:Added new combatant Twintania.  Job: N/A Level: 50 Max HP: 2778 Max MP: 0 Pos: (-6.27745,-5.304218,50.00586).
03:40123452:Added new combatant Twintania.  Job: N/A Level: 50 Max HP: 2778 Max MP: 0 Pos: (-6.27745,-5.304218,50.00586).
03:40123453:Added new combatant Twintania.  Job: N/A Level: 50 Max HP: 2778 Max MP: 0 Pos: (-6.27745,-5.304218,50.00586).
03:40123454:Added new combatant Twintania.  Job: N/A Level: 50 Max HP: 2778 Max MP: 0 Pos: (-6.27745,-5.304218,50.00586).
03:40123455:Added new combatant Twintania.  Job: N/A Level: 50 Max HP: 2778 Max MP: 0 Pos: (-6.27745,-5.304218,50.00586).
03:40123456:Added new combatant The Scourge Of Meracydia.  Job: N/A Level: 50 Max HP: 20307 Max MP: 0 Pos: (-8.42909,17.4637,50.15326).
03:40123457:Added new combatant Twintania.  Job: N/A Level: 50 Max HP: 514596 Max MP: 0 Pos: (2.251731,4.753533,50.03756).
03:40123458:Added new combatant Twintania.  Job: N/A Level: 50 Max HP: 2778 Max MP: 0 Pos: (7.752398,1.972908,50.04842).
03:40123459:Added new combatant Twintania.  Job: N/A Level: 50 Max HP: 2778 Max MP: 0 Pos: (7.752398,1.972908,50.04842).
03:40123460:Added new combatant Twintania.  Job: N/A Level: 50 Max HP: 2778 Max MP: 0 Pos: (-6.27745,-5.304218,50.00586).
03:40123461:Added new combatant Twintania.  Job: N/A Level: 50 Max HP: 2778 Max MP: 0 Pos: (-6.27745,-5.304218,50.00586).
03:40123462:Added new combatant The Scourge Of Meracydia.  Job: N/A Level: 50 Max HP: 20307 Max MP: 0 Pos: (8.960839,18.12193,50.66183).
03:40123463:Added new combatant The Scourge Of Meracydia.  Job: N/A Level: 50 Max HP: 20307 Max MP: 0 Pos: (18.30528,3.778645,50.44044).

```

In heavy zones (e.g. Eureka), combatants may be culled if there are too many things nearby. Usually other players are culled first, but mobs can be as well. Eureka NMs (and S ranks) solve this by having a flag on them that allows them to be seen via AddCombatant message from anywhere in the zone, which is why it is possible to write triggers for when these pop.

# 04: RemoveCombatant
This message is sent when an object is removed from the scene, either because the player has moved too far away from it, it has died, or the player has changed zones.

Structure:  `04:[ObjectId]:Removing combatant [Combatant Name]. Max HP: [Max-HP-Value]. Pos: ([X-Pos],[Z-Pos],[Y-Pos])`

Examples:

```
04:10987654:Removing combatant Knyssa Callistis.  Max HP: 85329. Pos: (-776.6765,152.5261,-671.2197)
04:40123462:Removing combatant Frozen Void Dragon.  Max HP: 348652. Pos: (-710.7075,49.39039,-646.7071)
```
# 0D: CombatantHP
If you have the  **Include HP for Triggers**  setting turned on in the  **FFXIV Settings**  tab of ACT, then it will emit log lines for every percentage change of every entity.

This is often used for phase change triggers.

Structure:  `0D:[Target Name] HP at [HP-Value]%.`

Examples:

```
0D:Striking Dummy HP at 96%.
0D:Knyssa Callistis HP at 98%.
```

# 14: NetworkStartsCasting
For abilities with cast bars, this is the log line that specifies that a player or a monster has started casting an ability. This precedes a log line of type  `15`,  `16`, or  `17`  where it uses the ability or is interrupted.

Structure:  `14:[Source ID]:[Source Name] starts using [Ability Name] on [Target Name].`

Examples:

```
14:5B2:Twintania starts using Death Sentence on Knyssa Callistis.
14:1D51:Knyssa Callistis starts using Verthunder on Striking Dummy.

```

The value after  `14`  is the 4 byte  **Ability ID**.

These are usually (but not always) associated with game log lines that either look like  `00:282B:Shinryu readies Earthen Fury.`  or  `00:302b:The proto-chimera begins casting The Ram's Voice.`

# 15: NetworkAbility
This is an ability that ends up hitting a single target (possibly the caster's self). The reason this is worded as "ends up hitting" is that some AoE abilities may only hit a single target, in which case they still result in type `15`. For example, in UCoB, if Firehorn's fireball in Nael phase hits the whole group, it will be a `16` type. If one person runs the fireball out and it only hits them, then it is type `15` because there's only one target. If your trigger includes the message type, it is usually best to write your regex as `1[56]` to include both possibilities. Ground AoEs that don't hit anybody are type `16`.

Example:
`15:10686258:Knyssa Callistis:07:Attack:40001299:Striking Dummy:710003:9420000:0:0:0:0:0:0:0:0:0:0:0:0:0:0:2778:2778:0:0:1000:1000:-653.9767:-807.7275:31.99997:66480:74095:4560:4560:1000:1000:-653.0394:-807.9677:31.99997:`

|Index|Example|Explanation
|--|--|--|
|0|15|Type ID (in hex)
|1|10686258|Caster Object ID
|2|Knyssa Callistis|Caster Name
|3|07|Ability ID
|4|Attack|Ability Name
|5|40001299|Target Object ID
|6|Striking Dummy|Target Name
|7|710003|Ability Flags ([see below](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#ability-flags))
|8|9420000|Ability Damage ([see below](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#ability-damage))
|9-22|0|Special Case Shifts ([see below](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#special-case-shifts))
|23|2778|Target Current HP
|24|2778|Target Max HP
|25|2778|Target Current MP
|26|2778|Target Max MP
|27|1000|Target Current TP
|28|1000|Target Max TP
|29|-653.9767|Target *x* Position
|30|-807.7275|Target *y* Position
|31|31.99997|Target *z* Position
|32|66480|Caster Current HP
|33|74095|Caster Max HP
|34|4560|Caster Current MP
|35|4560|Caster Max MP
|36|1000|Caster Current TP
|37|1000|Caster Max TP
|38|-653.0394|Caster *x* Position
|39|-807.9677|Caster *y* Position
|40|31.99997|Caster *z* Position

Network ability lines are a combination of raw network data (e.g. the  `710003`  ability flags and the  `9420000`  damage flags) and frequently sampled data from memory (e.g. the  `66480`  current hp value and  `-653.0394`  x position).

This means that there's a number of caveats going on to handling all the data in these lines. The raw network data is subject to change over time from FFXIV servers. Also, the data from memory may be slightly stale and out of date.

### Ability Flags
Damage bitmasks:
-  `0x01` = dodge
-  `0x03` = damage done
-  `0x05` = blocked damage
-  `0x06` = parried damage
-  `0x33` = instant death
-  `0x100` = crit damage
-  `0x200` = direct hit damage
-  `0x300` = crit direct hit damage

Heal bitmasks:
- `0x00004` = heal
- `0x10004` = crit heal

Other bitmasks appear on particular abilities, and can indicate whether Bane missed or hit recipients. However, these all appear ability-specific.

Some of these flags also indicate whether the ability is part of a combo or not and whether the positional was hit. However, these values do not seem to be consistent between jobs.

For example, the flags for successful trick attack are  `28710.03`. The  `.`  here represents 0-3 as the trick may crit, direct hit, both, or neither. The flags for a missed trick attack are  `710.03`. Thus, there's a  `0x28700000`  mask applied here when the positional is correct, which was determined via experimentation.

If you care about specific ability flags, you likely have to do this research yourself.

### Ability Damage
Damage bitmasks: 
- `0x1000` = hallowed, no damage
- `0x4000` = "a lot" of damage

The damage value in an ability usage is not the literal damage, because that would be too easy.

The formula to get from the damage value in the ability log line to the actual damage value is the following.

First, left-extend zeroes to 4 bytes (8 chars), e.g. `2934001` ⇨ `02934001`, or `1000` ⇨ 00001000.

The first two bytes (4 chars) are the damage.

Unless, if there is an 0x00004000 mask, then this implies "a lot" of damage. In this case, consider the bytes as ABCD, where C is 0x40. The total damage is calculated as D A (B-D) as three bytes together interpreted as an integer.

For example,  `424E400F`  becomes  `0F 42 (4E - OF = 3F)`  ⇨  `0F 42 3F`  ⇨ 999999

### Special Case Shifts
It is not clear what this represents, but sometimes the flags is replaced by one (or more) pairs of values.

The most likely case is that if flags is  `3F`, then the flags and damage are in index 9 and 10 instead of 7 and 8, respectively. In other words, when you see flags being a particular value, you need to shift everything over two to find the real flags. See the example below. It is also to be noted that this value has slowly increased over time and was  `3C`  back in 2017.

The other shift is that Plenary Indulgence lists the number of stacks in the flags as  `113`,  `213`, or  `313`  respectively. These are always followed by  `4C3`. Therefore, these should also be shifted over two to find the real flags.

### Ability Examples
1.  18216 damage from Grand Cross Alpha (basic damage)  `16:40001333:Neo Exdeath:242B:Grand Cross Alpha:1048638C:Knyssa Callistis:750003:47280000:1C:80242B:0:0:0:0:0:0:0:0:0:0:0:0:36906:41241:5160:5160:880:1000:0.009226365:-7.81128:-1.192093E-07:16043015:17702272:12000:12000:1000:1000:-0.01531982:-19.02808:0:`
    
2.  82538 damage from Hyperdrive (0x4000 extra damage mask)  `15:40024FBA:Kefka:28E8:Hyperdrive:106C1DBA:Knyssa Callistis:750003:426B4001:1C:28E88000:0:0:0:0:0:0:0:0:0:0:0:0:35811:62464:4560:4560:940:1000:-0.1586061:-5.753153:0:30098906:31559062:12000:12000:1000:1000:0.3508911:0.4425049:2.384186E-07:`
    
3.  22109 damage from Grand Cross Omega (:3F:0: shift)  `16:40001333:Neo Exdeath:242D:Grand Cross Omega:1048638C:Knyssa Callistis:3F:0:750003:565D0000:1C:80242D:0:0:0:0:0:0:0:0:0:0:41241:41241:5160:5160:670:1000:-0.3251641:6.526299:1.192093E-07:7560944:17702272:12000:12000:1000:1000:0:19:2.384186E-07:`
    
4.  15732 crit heal from 3 confession stack Plenary Indulgence (:?13:4C3: shift)  `16:10647D2F:Fugu Fox:1D09:Plenary Indulgence:106DD019:Knyssa Callistis:313:4C3:10004:3D74:0:0:0:0:0:0:0:0:0:0:0:0:7124:40265:14400:9192:1000:1000:-10.78815:11.94781:0:11343:40029:19652:16451:1000:1000:6.336648:7.710004:0:`
    
5.  Instant death Twister  `16:40004D5D:Twintania:26AB:Twister:10573FDC:Knyssa Callistis:33:0:1C:26AB8000:0:0:0:0:0:0:0:0:0:0:0:0:43985:43985:5760:5760:910:1000:-8.42179:9.49251:-1.192093E-07:57250:57250:0:0:1000:1000:-8.565645:10.20959:0:`
    
6.  Zero damage targetless AoE (E0000000 target)  `16:103AAEE4:Knyssa Callistis:B1:Miasma II:E0000000::0:0:0:0:0:0:0:0:0:0:0:0:0:0:0:0::::::::::19400:40287:17649:17633:1000:1000:-0.656189:-3.799561:-5.960464E-08:`

# 16: NetworkAOEAbility
This is an ability usage in game that ends up hitting multiple actors or no actors at all.

See:  [15: NetworkAbility](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#15-networkability)  for a discussion of the difference between  `NetworkAbility`  and  `NetworkAOEAbility`.

# 1A: NetworkBuff
This message is the "gains effect" message for players and mobs gaining effects whether they are good or bad.

Structure:  `1A:[ObjectId]:[Target Name] gains the effect of [Status] from [Source Name] for [Float_Value] Seconds`

Examples:

```
1A:105EDD08:Knyssa Callistis gains the effect of Sprint from Knyssa Callistis for 20.00 Seconds.
1A:10660108:Fugu Fox gains the effect of Protect from Carissa Cassa for 1800.00 Seconds.
1A:405EFA09:Ovni gains the effect of Aero II from  for 18.00 Seconds.
```

The "Source Name" can be blank here (and there will be two spaces like the above example if that's the case).

This corresponds to game log messages that look like this: 
```
00:12af:The worm's heart suffers the effect of Slashing Resistance Down.
00:112e:Knyssa Callistis gains the effect of The Balance.
00:08af:You suffer the effect of Burning Chains.
```

Although game messages differentiate between buffs and debuffs, log message type  `1A`  includes all effect types (both positive and negative).

You cannot count on the time remaining to be precise. In rare cases, the time will already have counted down a tiny bit. This matters for cases such as UCoB Nael phase Doom debuffs.

# 1B: NetworkTargetIcon (Head Markers)
Structure:  `1B:[ObjectId]:[Player Name]:[Unknown1 (4 bytes)]:[Unknown2 (4 bytes)]:[Type (4 bytes)]:0000:0000:0000`

Examples:

```
1B:10686258:Cadance Crystalheart:0000:0000:0027:0000:0000:0000:
1B:106F0213:Knyssa Callistis:0000:0EE3:0061:0000:0000:0000:
```

The different head marker types (e.g. `0027` or `0061` in the examples above) are consistent across fights as far as which marker they _visually_ represent. (Correct _resolution_ for the marker mechanic may not be.) For example, `0039` is the meteor marker in Shinryu EX adds phase and the Baldesion Arsenal Ozma fight. The data following the type always appears to be zero in practice, although `Unknown1` and `Unknown2` infrequently have non-zero values. It's unclear when the head markers disappear and what either of these unknown values mean.

Also, this appears to only be true on later fights. Turn 5 Fireball and Conflagration head markers are actions from Twintania and not `1B` lines. It seems likely this was implemented later and nobody wanted to break old content by updating it to use newer types.

Some examples of head markers are as follows:
|Marker Code|Name|Sample Locations|
|--|--|--|
|000[1-2,4]|Prey Circle (Orange)|O6S, The Burn (second boss)
|003[2-5]|Sword Markers (1-4)|Ravana N/EX, Twinning (first boss), Grand Cosmos (final boss)
|0057|Flare|O4N/S, E2N/S
|00B9|Yellow Triangle (spread)|E4S
|00BA|Orange Square (stack)|E4S
|00BB|Blue Square (big spread)|E4S
|00BF|Granite Gaol|E4S

# 1E: NetworkBuffRemove
This is the paired "end" message to the [1A: NetworkBuff](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#1a-networkbuff) "begin" message. This message corresponds to the loss of effects (either positive or negative).

Structure:  `1E:[ObjectId]:[Target Name] loses the effect of [Status] from [Source Name]`

Examples:

```
1E:10657868:Knyssa Callistis loses the effect of Sprint from Knyssa Callistis.
1E:10299838:Fugu Fox loses the effect of Protect from Carissa Cassa.
1E:40686258:Ovni loses the effect of Aero II.
```

# 21: Network6D (Actor Control Lines)
Actor control lines are for several miscellaneous zone commands:

-   Changing the music
-   Resetting an entire zone after a wipe
-   Limit gauge for bosses
-   Updates on time remaining (periodically, and after a clear)

Structure:  `21:ZoneID (4 bytes):Command (4 bytes):Data (4x 4? byte extra data)`

Examples:

```
21:8003753A:40000010:00:00:00:00
21:80034E52:8000000D:1601:00:00:00
21:80037543:80000004:257:00:00:00

```

The ZoneID is constant for a particular zone across games, but does not necessarily reflect the same ZoneID from the [ChangeZone](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#01-changezone) message.

Wipes on most raids and primals these days can be detected via this regex:  `21:........:40000010:`. However, this does not occur on some older fights, such as coil turns where there is a zone seal.

Known types:

-   Initial commence:  `21:zone:40000001:time:`  (time is the lockout time in seconds)
-   Recommence:  `21:zone:40000006:time:00:00:00`
-   Lockout time adjust:  `21:zone:80000004:time:00:00:00`
-   Charge boss limit break:  `21:zone:8000000C:value1:value2:00:00`
-   Music change:  `21:zone:80000001:value:00:00:00`
-   Wipe 1:  `21:zone:40000010:00:00:00:00`  (always comes before Wipe 2)
-   Wipe 2:  `21:zone:40000012:00:00:00:00`  (always comes after Wipe 1)

Still unknown:

-   `21:zone:40000003:00:00:00:00`  (victory?)
-   `21:zone:40000005:00:00:00:00`  (fade to black during wipe?)
-   `21:zone:40000007:00:00:00:00`

# 22: NetworkNameToggle
This log message toggles whether the nameplate for a particular entity is visible or not. This can help you know when a mob is targetable, for example.

Structure:  `22:[ObjectId]:[Target Name]:[ObjectId]:[Target Name]:[Display State]`

Examples:
```
22:105E3321:Knyssa Callistis:105E3321:Callistis:01
22:40018065:Twintania:40018065:Twintania:00
```

# 23: NetworkTether
This log line is for tethers between enemies or enemies and players. This does not appear to be used for player to player skill tethers like Dragon Sight or Cover. (It can be used for enemy-inflicted player to player tethers such as Burning Chains in Shinryu N/EX.)

Structure:  `23:[SourceId]:[SourceName]:[TargetId]:[TargetName]:[Unknown1 (4 bytes)]:[Unknown2 (4 bytes)]:[Type (4 bytes)]:[TargetId]:[Unknown3 (4 bytes)]:[Unknown4 (4 bytes)]:`

Examples:
```
23:40015B4E:Weapons Node:40015B4D:Gravity Node:751E:0000:000E:40015B4D:000F:7F4B:
23:4000E84B:Zu Cockerel:1048638C:Knyssa Callistis:0000:0000:0006:1048638C:000F:7FEF:
23:40001614:Omega:10686258:Knyssa Callistis:0023:0000:0054:10686258:000F:0000:
```

The type of tether in the above three lines are  `000E`,  `0006`, and  `0054`  respectively.

Like [1B: NetworkTargetIcon (Head Markers)](https://github.com/lexxiesia/xiv_triggernometry/wiki/Regex-Log-Lines-Overview#1b-networktargeticon-head-markers), type is consistent across fights and represents a particular visual style of tether.

There are also a number of examples where tethers are generated in some other way:

-   Ultima's Aetheroplasm orbs: NpcSpawn parentActorId set to opposite orb
-   T12 Redfire orb: NpcSpawn parentActorId set to target
-   T13 Dark Aether orbs: NpcSpawn parentActorId and targetId set to target player
-   Suzaku Extreme birbs: who knows
-   Player to player tethers (Dragon Sight, Cover, Fairy tether)