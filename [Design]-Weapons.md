Weapons define 1 or more skills.
For simplicity, if a unit owns a weapon, it will get all the skills related to the weapon.

# Sword
_Basic weapon for close range warriors_
## Skills
* Sword

| Type | base | dest 
| ---- | ---- | ----
| H | 0,0 | 0,1
```
    --- ^ ---
  /           \
 /             \
/               \
\               /
 \             /
  \           /
    ---------
```
___
# Daggers
_Two small blades for hit & run strategies_
## Skills
* Daggers

| Type | base | dest 
| ---- | ---- | ----
| H | 0,0 | 1,0
| H | 0,0 | -1,0
```
    ---------
  /           \
 <             >
/               \
\               /
 \             /
  \           /
    ---------
```
___
# Spear
_Thrust weapon with some range_
## Skills
* Spear

| Type | base | dest 
| ---- | ---- | ----
| H | 0,0 | 1,0
| H | 0,0 | 2,0
```
        ^
    ----2----
  /           \
 /             \
/               \
\               /
 \             /
  \     ^     /
    ----1----
  /           \
 /             \
/               \
\               /
 \             /
  \           /
    ---------
```
___
# Bow
_Low damage but far range_
## Skills
* Bow

___
# Crossbow
_High damage on medium range_
## Skills
* Crossbow