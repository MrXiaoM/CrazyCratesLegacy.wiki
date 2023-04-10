# What is Guaranteed Bonus?
It is also called `保底` in Chinese. When player open the crate for a specific count. A special crate will be opened. The special crate only contains rare items.

For example, open the crate 99 times in total to get a rare S-level equipment. You can also get the equipment with a very low chance when you don't open the special crate.

# How to Configurate GB?
Add the below lines to the top of config, above `Crate:`
```
Guaranteed-Bonus:
  # the `specific count` to open the special crate
  Times: 99
```
Then add `BonusChance` to the prize which you want it appear in the special crate. For example
```
Guaranteed-Bonus:
  # the `specific count` to open the special crate
  Times: 99
Crate:
  # omit...
  Prizes:
    1:
      DisplayName: '&e$10'
      MaxRange: 100
      Chance: 60
    2:
      DisplayName: '&eDiamond'
      MaxRange: 100
      Chance: 30
    3:
      DisplayName: '&eIron Ingot'
      MaxRange: 100
      Chance: 50
    4:
      DisplayName: '&eExtreme Sword'
      MaxRange: 100
      Chance: 1
      BonusChance: 50
    5:
      DisplayName: '&eExtreme Helmet'
      MaxRange: 100
      Chance: 1
      BonusChance: 50
```
When player open the crate for 99 times in total, the count reset to 0 and open the special crate, which contains `&eExtreme Sword` and `&eExtreme Helmet`.

# Placeholders
```
Guaranteed-Bonus:
  Times: 99

%crazycrates_<crate>_guaranteed_bonus_times% : 99
%crazycrates_<crate>_guaranteed_bonus_times_now% : 5
%crazycrates_<crate>_guaranteed_bonus_times_last% : 94
```