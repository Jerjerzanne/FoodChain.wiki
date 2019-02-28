### **Soldier**

Patrol : Soldiers will have a small patrolling area, which they will walk back and forth from the area given. They will have a **detection cone** to search and detect the player. 

Each soldier will have their own list of tasks to do given by the command center. After they finish all their task, they will go look for a computer to get new tasks. They will have **a list of type stack**, which the patrol order will always be at the bottom of the stack. If a new order is available, they will do that order first before continuing patrolling.

### **Drone** 

Patrol : Drones will have a patrol routine in an area and can go in vents. When they arrive at the vent, they will send a request to the command center, then will enter in the vent and have a new destination in the vent. After they go out of the vent, they go back to their normal patrol routine in the corridor. 

Each drone will also have their own list of task. However, if they finish their task, the command center will automatically give them new task. Thus, they don't need to go to a computer to retrieve new orders. They will also have a **stack list**, which the patrol order will always be at the bottom of the stack. If a new order is available, they will do that order first before continuing patrolling.