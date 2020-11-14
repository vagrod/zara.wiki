This class is responsible for controlling all player's health parameters, such as:
- Food Level
- Water Level
- Stamina
- Top Blood Pressure
- Bottom Blood Pressure
- Heart Rate
- Body Temperature
- Fatigue Level
- Wetness Level
- Oxygen Level
- Movement speed and movement ability

The main code of this class is being called once per **HealthUpdateInterval** constant real seconds (currently, once per second) and modifies player parameters according to environment, player condition (running, walking, falling, sleeping), current side effects, player's current diseases and injuries.\
All player parameters are linked to game time, so we can easily fast-forward time in game, and all parameters will be calculated correctly. This is crucial for sleep and blackouts -- where time is being fast-forwarded by minutes or hours. \
**HealthController** also "animates" current player parameters, so they are not "staying still" all the time.

Generally, the task of the Health Controller is to take the "healthy" ("etalon") player state every HealthUpdateInterval real seconds, add to it all the disease and monitors bonuses, and notify the world outside about the health events if any.

This class contains the following sub-controllers:
- **WetnessController**
- **UnderwaterEffectsController**
- **RunningHealthEffectsController**
- **FatigueHealthEffectsController**
- **InventoryHealthEffectsController**
- **ActiveMedicalAgentsMonitorsNode**

### HealthController triggers the following game events:

**Health-related deaths (from natural causes):**
- Disease death
- Overdose death
- Heart failure death
- Vitals death (low or high blood pressure, low or high body temperature, low or high heart rate)
- Blood level death
- Dehydration death
- Starvation death

**Visual effects (dizziness, blackouts and LSD):**

- Disease dizziness
- Disease blackout
- Fatigue dizziness
- Fatigue blackout
- Blood level dizziness
- Blood level blackout
- Low body temperature dizziness
- Low body temperature blackouts
- LSD effect trigger

**Force sleep**

- Fatigue force-sleep
- Sedative force-sleep

**Other health-related events**

- Sneeze
- Cough
- High pressure
- Intense running

### Other submodules are triggering these game events:

**Other Deaths:**
- Hypothermia death
- Hyperthermia death
- Drowning death (when oxygen ends)
- Drowning event (when stamina ends)

**Other events:**
- Player freezed by inventory overload

**HealthController** contains the following public properties:
- **Status** (current core health parameters)
- **WetnessLevel** (readonly)
- **IsWet** (readonly)
- **IsTired** (readonly)
- **IsExhausted** (readonly)
- **IsExtremelyExhausted** (readonly)
- **IsSleepDisorder** (readonly)
- **IsSleepAllowedByMedicine**  (readonly)
- **IsInventoryOverload** (readonly)
- **OxygenLevel** (readonly)
- **UnconsciousMode**
- **Medicine**

**UnconsciousMode** can be set from outside. If true, this flag tells **HealthController** to trigger **UnconsciousMode** behavior (this property is true when player is sleeping for example).