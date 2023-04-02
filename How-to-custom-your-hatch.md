# custom your own hatch for your turret:

## 1.Add a patch to your turret:

###  [How to add patch](https://github.com/Sam-ie/Ground-Turret-Mod/blob/main/1.4/Patches/RedSun.xml)

### input this in your mod/Patches. Finish!

# custom all of hatch:

## 1.[Make Building Def](https://github.com/Sam-ie/Ground-Turret-Mod/blob/main/1.4/Defs/your_own_Hatch.xml)

## 2.Same as [How to add patch](https://github.com/Sam-ie/Ground-Turret-Mod/blob/main/1.4/Patches/RedSun.xml)

# change CSharp:

## 1.edit code [here](https://github.com/Sam-ie/Ground-Turret-Mod/blob/main/Source/Source/GTM_Comp.cs) at:

```
// To do: Add your unusual-sized makelist here
// Example:
// if (!UsualSize && this.parent.def.size.x > 4 && this.parent.def.size.z > 6)
//     thing = GenSpawn.Spawn(ThingMaker.MakeThing(ThingDef.Named("GTM_Hatch_unusualHuge"), thatstuff), loc, map, 0);
// End to do
```

## 2.then the same as custom all of hatch.