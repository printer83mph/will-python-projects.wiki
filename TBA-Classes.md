# Classes

## Cow
All other classes are based off of this. Has int hp, int max_hp, string name, and boolean alive.

### Construction
 - int start_hp - sets hp and max_hp

By default:
 - name set to "Cow"
 - alive set to True

### Methods
 - rename - string name - renames Cow to name
 - kill - sets alive to False
 - hurt - int amt - decreases hp by amt
 - heal - int amt - increases hp by amt, doesn't go over max hp
 - health_up - int amt = 1 - increases max_hp by amt
 - talk - prints "Moo"

## Bull
Inherits from Cow. Can attack.

### Construction
 - int start_hp - sets hp and max_hp

By default:

// WIP