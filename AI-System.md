# AI System
The AI interface is long overdue for a rewrite. There were too many changes that made porting a lot harder. So, let's figure this out.

## Scope
First we have to make sure the original HSP interface is well understood. Here are the relevant parts:

### cRelation(cc)
*Purpose:* This is a property on characters that determines the attitude of the character towards the player. If they hate the player, the allies hate them by proxy.

```hsp
if cRelation(cc)=cAlly{
    if cRelation(cellChara)=cEnemy:cTarget(cc)=cellChara:else:blockedByChara=true
}
```

This can have one of the following values:

```hsp
#define global cAlly		10
#define global cNeutral		0
#define global cDislike		-1
#define global cHate		-2
#define global cEnemy		-3
```

- cAlly: They are in the player's party, temporary or not. This means their index should be < 16.
- cNeutral: You normally displace them when walking into them. They can still get healed by AoE magic and similar.
- cDislike: You melee them when walking into them. They won't actively seek you out as a target, though.
- cHate: I think this is caused by bashing someone who is neutral. The next bash causes them to turn into `cEnemy`.
- cEnemy: They will actively search for and target you, and allies will do the same vice versa.

### cOrgRelation(cc)
*Purpose:* Original relation of the character, for ignoring temporary things like anger from bashing. This allows you to reset the aggro of hostile guards with Incognito.

```hsp
if cRelation(cnt)<=cHate:cAiAggro(cnt)=0 : cRelation(cnt)=cOrgRelation(cnt):cEmoIcon(cnt)=emoQuestion+extEmo*2
```

### cAiAggro(cc)
*Purpose:* Property on a character indicating, well, aggro. It ticks down each AI action, and if it reaches 0 the AI will reset its target.

```hsp
flt :chara_create -1,p,x,y :cAiAggro(rc)=1000:cTarget(rc)=pc
```

### cTarget(cc)
*Purpose:* Target character index.

```hsp
cTarget(cc)=fireGiantId:cAiAggro(cc)=500
```

### cAiItem(cc)
*Purpose:* Item the AI is about to use. Set when trading consumables. They will use the appropriate action based on the item's category on the next turn, if nothing else is happening.

```hsp
if (a=fltFood)or(a=fltPotion)or(a=fltScroll) :cAiItem(rc)=ci
```

```hsp
a=iType(ci)
if cRelation(cc)!cNeutral:cAiItem(cc)=0
if a=fltFood:if (cRelation(cc)=cAlly)&(cHunger(cc)>defAllyHunger):else{
    goto *act_eat
    }
if a=fltPotion : goto *act_drink
if a=fltScroll : goto *act_read
```

### cActHeal(cc)
*Purpose:* ID of a spell or action the character will use when their health is below 25%.

```hsp
efId=cActHeal(cc)
if (efId>=headSpell)&&(efId<tailSpell){
    call cast,(npcCostMp=true):if stat=true : goto *turn_end
}else{
    if efId>=headSpAct:call action:if stat=true:goto *turn_end
}
```

### cAiDistance(cc)
*Purpose:* If the AI is not exactly this distance from the target, they will try moving closer 1 / `cAiMoveFreq(cc)` times.

```hsp
if distance!cAiDistance(cc){
    if rnd(100)<cAiMoveFreq(cc):goto *ai_followMove			
}
```

### cActIndex(cc)
*Purpose:* The meat of the AI. This is what determines the usual action the AI could take. It's composed as `(subActCount * 10) + mainActCount`. There is a list of the appropriate length in `cdata` holding the possible action IDs.

If the ID is a spell or action ID, the AI will use it (dependent on MP for spells).

```hsp
act=cdata(headActMain+rnd(cActIndex(cc)¥10),cc)
```

Possible main actions.

```hsp
#define global actMelee 	-1
#define global actRange		-2
#define global actWaitMelee 	-3
#define global actRandomMove	-4
```

- actMelee - Falls through. Melee is the default action regardless.
- actRange - Preemptively tries to fire before doing anything else. They will still check at the end if nothing else matches.
- actWaitMelee - Skips the logic for moving closer, but tries ranged or melee attacks instead. Used by ranged units and such.
- actRandomMove - Picks a random surrounding tile and moves there if not blocked.

In addition, there's some hardcoded logic for getting a ranged weapon out or moving towards the target if everything else falls through.

### cAiSub(cc)
*Purpose:* Chance the AI will take its sub action, if it's nonzero.

```hsp
if cAiSub(cc)!0 : if cAiSub(cc)>rnd(100) {
    ; ...
}
```

Possible sub actions. These are all dependent on the NPC throw distance, which is hardcoded at `defNpcFovThrow` (8).

```hsp
#enum global headActThrow	=-10000
#enum global actThrowPotionMinor
#enum global actThrowPotionMajor
#enum global actThrowPotionGreater
#enum global actThrowSalt
#enum global tailActThrow
```

- actThrowPotionMinor - Creates a potion from a specified set, then throws it.
- actThrowPotionMajor - Same as above, different potions.
- actThrowPotionGreater - Same as above, different potions.
- actThrowSalt - Creates salt instead.

### cAiSaveMana
*Purpose:* A flag that causes the AI to cheat and gain back some MP if they're running low when trying to cast a spell from `cActIndex(cc)`. It seems to only be used by the mine dog.

```hsp
if cMP(cc)<cMMP(cc)/7 : if (rnd(3))or(cc<maxFollower)or(cQuality(cc)>=fixGreat)or(cBit(cAiSaveMana,cc)):cMP(cc)+=cLevel(cc)/4+5:goto *turn_end
```

### cAiCalm(cc)
*Purpose:* Determines what happens when the AI has nothing better to do.

Possible options:

```hsp
#enum global aiNull=0
#enum global aiRoam
#enum global aiDull
#enum global aiStand
#enum global aiFollow
#enum global aiSpecial
```

- aiNull - Unused.
- aiRoam - Picks a random surrounding tile and moves there if not blocked.
- aiDull - Same as `aiRoam`, except if the character has a designated position, they will generally try to stay near that point. Used so shopkeepers don't go wandering off.
- aiStand - Does nothing.
- aiFollow - Skips a lot of logic like getting drunk or using items and instead follows the player around. Used by \<Gwen\> the innocent.
- aiSpecial - If the character matches an ID, does some special logic, otherwise the same as `aiRoam`.

## Other weird things.

- Pet arena logic gets inserted for changing targets and such.

## Other variants.
Of course, we should take into consideration things like Elona+'s evolution system and Custom's user-editable AI.

### Plus

#### Evolution
When a pet is evolved, it gains some extra actions depending on the evolution. These get inserted dynamically.

### Custom

#### User AI
One of the revolutionary features that keeps everyone on Custom.
