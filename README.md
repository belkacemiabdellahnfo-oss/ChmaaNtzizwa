# ChmaaNtzizwa
Tamughli tameqrant ghaf chrida i dixedmen ssix n chmaa i nesrussur daxel n teghrast aken ad yevnu fellas weglaf n tzizwa tixamin i tament


# Beeswax Foundation Sheet Machine — Electronic Control Logic

## System Overview

Machine has **4 functional zones** to control:

```
[Hopper/Receiver] → [Boiler] → [Pump/Roller Feed] → [Cold Press 40×15cm] → [Robot Arm] → [Box]
```

---

## I. Inputs & Outputs Table

| Signal | Type | Component |
|--------|------|-----------|
| `T1_SET` | Analog IN | Manual potentiometer (boiler setpoint) |
| `T1_READ` | Analog IN | Thermocouple / NTC sensor (boiler) |
| `T2_SET` | Analog IN | Semi-manual pot (cold receptor setpoint) |
| `T2_READ` | Analog IN | NTC sensor (cold receptor) |
| `MAT_LEVEL` | Digital IN | Float sensor / IR sensor (hopper full/empty) |
| `PROD_READY` | Digital IN | IR or pressure sensor (product formed) |
| `START` | Digital IN | Push button |
| `STOP / E-STOP` | Digital IN | Push button (NC) |
| `HEAT1` | Digital OUT | SSR relay → boiler heating element |
| `COOL2` | Digital OUT | Relay → Peltier / cold water pump |
| `PUMP_FEED` | Digital OUT | Motor driver → feed pump/roller |
| `ARM_EXTEND` | Digital OUT | Actuator signal |
| `ARM_GRIP` | Digital OUT | Servo / gripper |
| `ARM_RETRACT` | Digital OUT | Actuator signal |
| `ALARM` | Digital OUT | Buzzer + LED |

---

## II. Logic Functions

### 🔴 Zone 1 — Boiler Control (Manual Thermostat)

```
HEAT1 = START_FLAG AND (T1_READ < T1_SET) AND NOT(T1_READ > T1_MAX) AND NOT(E_STOP)
```

> Safety override: if T1 exceeds max safe temperature (e.g. 120°C for wax), heating cuts off and ALARM triggers.

```
ALARM = (T1_READ > T1_MAX) OR (T2_READ > T2_MAX) OR (MAT_LEVEL = EMPTY AND PUMP_FEED = ON)
```

---

### 🟡 Zone 2 — Feed Pump / Roller (Pooling Naps)

```
PUMP_FEED = START_FLAG AND BOILER_READY AND MAT_LEVEL_OK AND NOT(PROD_READY) AND NOT(E_STOP)
```

Where:
```
BOILER_READY = (T1_READ >= T1_SET - HYSTERESIS)   // e.g. ±3°C hysteresis
```

> The pump only runs when the boiler has reached its target temperature and the cold mold is free.

---

### 🔵 Zone 3 — Cold Receptor (Semi-manual Temperature)

```
COOL2 = START_FLAG AND (T2_READ > T2_SET) AND NOT(E_STOP)
```

> Semi-manual means T2_SET is adjusted by the operator via potentiometer but the cooling ON/OFF is automatic.

---

### 🟢 Zone 4 — Robot Arm Sequence (State Machine)

The arm operates as a **4-state sequential logic**:

```
STATE 0 (IDLE):
   IF PROD_READY = TRUE → go to STATE 1

STATE 1 (EXTEND TO MOLD):
   ARM_EXTEND = ON
   IF ARM_AT_MOLD = TRUE → go to STATE 2

STATE 2 (GRIP & LIFT):
   ARM_GRIP = ON
   WAIT 500ms → go to STATE 3

STATE 3 (RETRACT TO BOX):
   ARM_RETRACT = ON
   IF ARM_AT_BOX = TRUE → ARM_GRIP = OFF (release)
   WAIT 300ms → go to STATE 0
```

---

## III. Global Machine State Machine

```
[OFF] ──START──▶ [INIT: check sensors]
                      │
              All OK? ▼
           [BOILER HEATING]
                      │
         T1_READ≥T1_SET? ▼
            [PRODUCTION RUNNING]
            (PUMP + COOL2 + ARM active)
                      │
              STOP pressed ▼
           [CONTROLLED SHUTDOWN]
           (finish current cycle, then stop)
                      │
              E_STOP pressed ▼ (any time)
              [EMERGENCY STOP]
              (ALL outputs OFF immediately)
```

---

## IV. Recommended Hardware

| Function | Component |
|----------|-----------|
| Main controller | Arduino Mega 2560 or ESP32 |
| Boiler temp sensor | PT100 or Type-K thermocouple + MAX6675 |
| Cold receptor sensor | NTC 10kΩ + voltage divider |
| Heating control | 25A SSR (Solid State Relay) |
| Motor driver (pump) | L298N or IBT-2 |
| Robot arm actuators | Servo MG996R × 3 axes |
| Manual setpoint | 10kΩ potentiometer × 2 |
| Power supply | 12V/10A for logic + 220V circuit for heater |

---

## V. Wiring Block Diagram

```
220VAC ──┬──► SSR ──► Boiler Heater
         │
        PSU 12V
         │
         ├──► Arduino Mega / ESP32
         │        │
         │    [Analog IN] ◄── PT100 (T1) + NTC (T2) + Pots
         │    [Digital IN] ◄── START / STOP / PROD_READY / MAT_LEVEL
         │    [Digital OUT] ──► SSR (HEAT1)
         │                 ──► Relay (COOL2)
         │                 ──► L298N (PUMP)
         │                 ──► Servo driver (ARM)
         │                 ──► ALARM
         └──► Peltier / Cold water pump
```

---

## Next Steps

Tell me which part you want to go deeper on:
1. **Full Arduino/ESP32 code** for this logic
2. **Schematic drawing** (component-level circuit)
3. **PCB layout guidance**
4. **PLC ladder logic** version instead of microcontroller
