# Silenced
``Only for firearms excluding the Shotgun``

``Max Lvl: 1``

Just makes the gun more silent....

Also removes the distant gunfire sound effect.

perfect for stealth.

# Autofill
``Only for magazines``

``Max Lvl: 4``

This enchantment is used to load magazines automatically.

The higher the level, to more likely its going to fill.

***

**How it works:**

we calculate the chance at which its going to fill the mag every tick.

``` sudo
L = Level of enchantment

Chance = (L / 40) * 2.5
```

Then we pick a random number between 0 and 1.

then we check if the _Chance_ value is lower or equal to the random number.

if so, we fill the mag.

# Overflow

``Only for magazines and Shotguns``

``Max Lvl: 4``

This enchantment is used to increase the capacity of that item.

The higher the level, the more room it gets.

***

**How it works:**

When applied we get the default max capacity.

Then we calculate a value which is going to multiply the max capacity:

``` sudo
L = Level of enchantment
C = The default max capacity of the item

M = round(max(1, L/2) (we round the result and put a minimal value of 1)

Max = C * M
```

then we us the value ``Max`` for the new max capacity of the item.

# Steady Hands

``Only for firearms``

``Max Lvl: 2``

Reduces the recoil each level.

So no more neck cracking!

***

**How it works:**

OK this is pretty complicated.

But here it is,

First we get the base recoil of the gun ``Noted as R``

Then we get the ``recoil multiplier`` config value.

Lastly we get the level of the enchantment.

Then we do some math stuff.

Here is the rest of the formula:

``` sudo
R = base recoil of the gun
M = recoil multiplier config value
L = Level of enchantment

reduction = L * 2.6 / 10 + 1
result = R * M / reduction
```

Then we use the result for the new recoil value of the gun

Done!

> Why 2.6 you may ask? Well its a number i came up with during testing

