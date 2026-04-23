# Group Project: Physics (Mechanics)
## Topic: Automatic Door System Simulation

### 1. Applied Physics Concepts (Newton's Laws)
* **First Law (Law of Inertia):** The automatic glass doors remain stationary until the motion sensor detects an approaching customer. Once detected, the motor introduces a net external force to alter the door's state of motion. When closing, the door remains shut unless acted upon by the motor.
* **Second Law ($F=ma$):** To ensure the door opens quickly enough before the person arrives, the door must accelerate rapidly from rest. The force output required by the motor is calculated by the desired acceleration and mass of the door, while overcoming the effects of kinetic friction ($F_{motor} - F_{friction} = m \cdot a$). 
* **Third Law (Action and Reaction):** As the motor drives the belt attached to the door, it pulls with a certain force, and the sliding door pulls back with equal and opposite force. The door frame and mechanical track system must be sturdy enough to handle these reaction forces without bending.

---

### 2. Computations and Explanations
*Hypothetical values for the simulation:*
* **Mass of one sliding door panel ($m$):** $50 \text{ kg}$
* **Distance to open fully ($d$):** $1.0 \text{ m}$
* **Required opening time ($t$):** $0.8 \text{ s}$
* **Coefficient of kinetic friction ($\mu_k$):** $0.05$

**Step A: Calculate Required Acceleration ($a$)**
We know the kinematic equation is $d = v_0 t + \frac{1}{2} a t^2$. 
Since the door starts from rest ($v_0 = 0$):
* $1.0 = 0 + 0.5 \cdot a \cdot (0.8)^2$
* $1.0 = 0.32 \cdot a$
* $a = 3.125 \text{ m/s}^2$

**Step B: Calculate Friction Force ($F_f$)**
The normal force ($F_N$) equals $m \cdot g$ (since the floor is flat).
* $F_f = \mu_k \cdot (m \cdot g) = 0.05 \cdot (50 \cdot 9.81) = 24.525 \text{ N}$

**Step C: Calculate Motor Force required ($F_{motor}$)**
The net force required for acceleration is $F_{net} = m \cdot a$.
* $F_{net} = 50 \cdot 3.125 = 156.25 \text{ N}$
* The motor must overcome friction plus provide the acceleration force:
* $F_{motor} = F_{net} + F_f = 156.25 + 24.525 = 180.775 \text{ N}$

> **Conclusion on Computation:**  
> The door motor must apply roughly **181 Newtons of lateral force** to smoothly accelerate the 50kg glass door to an open position before the walking customer reaches the doorway.

---

### 3. System Model / Diagram
```mermaid
flowchart TD
    Start[Person Walks in Mall] --> Sensor{Distance < 5m?}
    Sensor -- Yes (In Zone) --> Controller[Controller Signals OPEN]
    Controller --> MotorOn[Motor Applies ~181N Force]
    MotorOn --> Accel[Door Accelerates (F=ma)]
    Accel --> Decel[Motor applies braking force midway]
    Decel --> OpenStat[Door reaches OPEN state]
    
    Sensor -- No (Leaves Zone) --> Wait[Hold Open For 2 Seconds]
    Wait --> CloseCmd[Controller Signals CLOSE]
    CloseCmd --> RevForce[Motor Applies Reverse Force]
    RevForce --> ClosedStat[Door reaches CLOSED state]
    
    OpenStat --> Sensor
    ClosedStat --> Sensor
```

---

### 4. Algorithm / Pseudocode
```javascript
const DOOR_MASS = 50; 
const FRICTION = 24.5; // Newtons
const MAX_OPEN = 1.0;  // Meters

function updatePhysicsLoop(deltaTime) {
    let distanceToPerson = getSensorDistance();
    
    // 1. Logic Gate / Sensor
    if (distanceToPerson < 5.0 && distanceToPerson > -1.5) {
        if (doorState == "CLOSED" || doorState == "CLOSING") {
             doorState = "OPENING";
        }
    } else {
        if (doorState == "OPEN" || doorState == "OPENING") {
             doorState = "CLOSING";
        }
    }

    // 2. Determine Required Motor Force
    let motorForce = 0;
    if (doorState == "OPENING") {
        if (doorDisplacement < MAX_OPEN * 0.4) {
             motorForce = 181.0; // Accelerate outwards
        } else if (doorDisplacement < MAX_OPEN) {
             motorForce = -130.0; // Braking/Decelerating force
        } else {
             doorState = "OPEN";
        }
    } else if (doorState == "CLOSING") {
        if (doorDisplacement > MAX_OPEN * 0.4) {
             motorForce = -181.0; // Accelerate inwards
        } else if (doorDisplacement > 0) {
             motorForce = 130.0; // Braking force
        } else {
             doorState = "CLOSED";
        }
    }

    // 3. Newton's Second Law Integration
    // Net force subtracts kinetic friction opposing the motion
    let netForce = motorForce - Math.sign(velocity) * FRICTION;
    
    let acceleration = netForce / DOOR_MASS;
    velocity += acceleration * deltaTime;
    doorDisplacement += velocity * deltaTime;
}
```

---

### 5. Results and Conclusions
This physics simulation successfully demonstrates Newton’s laws operating within an automated electronic system. By calculating necessary forces ($F=ma$) and accounting for kinetic friction, we accurately determine the motor specifications needed. Programmatic logic bridges the gap between hardware sensors and mechanical actions, allowing systems to autonomously control physical acceleration and deceleration seamlessly, keeping pedestrians safe and maintaining efficient flow in a shopping mall environment.
