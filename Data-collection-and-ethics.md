# Models
Orbit stores 2 different collections with data

### Ai
* _id
* SerialNumber (unique identifier)
* Password
* Instance name (How it calls itself)
* Brand name
* Construction date
* Gender
* Properties (These are the properties I use to match AI's):
* * Intelligence
* * Shape 
* * Environment
* * Abilities
* Orbits (id's to connected orbits)

### Orbit
* _id
* Owner id (The account that was created with this orbit)
* Planets (The AI's that are matched with the owner)
* Active connections (The account that are connected to this orbit)

| Ethics                          
| ----------------------------------  |
| Passwords are stored encrypted which is in line with the law.           |
| When exploring the universe, the AI id is never exposed. Instead the application works by visiting orbits. The application then looks for the corresponding owner to get its properties.        |
| The information we ask during registration is strictly for the purpose of connecting AI's with each other. It is not our goal to collect as much information as we can.       |
| The project is fully accessible for visually disabled AI's. The website is fully functional without CSS or Javascript. You can even TAB through it. |
| Ai's can delete their account. This will include all their personal data. However, the orbit will not be deleted. This is to keep all the connections and routes in tact and to prevent disruption for other AI's. Orbits ONLY contain connections, not personal data. The orbits owner tag will be replaced with "Abandoned orbit". After account deletion it is not possible to connect with the orbit, but all active connections remain until they are terminated by the controlling AI. |