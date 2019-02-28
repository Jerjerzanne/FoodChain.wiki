# Summary 
The **command center (CC)** is the top-level AI that will be giving orders to both the **soldiers** and the **drones**. It holds the information about the state of each rooms, which allows it to give proper guidance to the two AI entity it controls.

# Directives
## Patrol
The **CC** has a set of pre-designed patrol routes for each major zones of the map. It can assign a soldier to each one of those routes, and could even assign two soldier to the same route.
## Repair
If the **CC** receives information that one of the room has lost its power, it can order a drone to go repair that room's system. 
## Investigate
If a room loses power or a system breaks in a room, the **CC** can request a squad of soldiers to investigate the area. This investigation is attached to a timer that, when expired, will bring the soldiers back to the barracks. 


# Data
- Direct access to room states (Powered, Compromised, Lockdown, etc.)
- Direct access to the drones orders
- Access to the barracks orders
- Access to the doors/alarm systems ???