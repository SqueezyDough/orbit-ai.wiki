# Orbit stores 2 different collections with data

## Ai
* _id
* SerialNumber (unique identifier)
* Password
* Instance name (How it call itself)
* Brand name
* Construction date
* Gender
* Properties (These are the properties I use to match AI's):
* * Intelligence
* * Shape 
* * Environment
* * Abilities
* Orbits (id's to connected orbits)

## Orbit
* _id
* Owner id (The account that was created with this orbit)
* Planets (The AI's that are matched with the owner)
* Active connections (The account that are connected to this orbit)



