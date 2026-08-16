# Professional PLC Project Documentation

> A practical engineering reference for documenting PLC, HMI, electrical control, automation, commissioning, and maintenance projects.

---

## 1. Purpose

The purpose of this documentation standard is to ensure that a PLC project can be understood, maintained, tested, commissioned, and modified by another engineer or technician without relying on the original programmer.

A professional PLC project should document:

* What the system does
* How the system is supposed to operate
* What hardware is installed
* How the hardware is wired
* How the PLC program is structured
* How the HMI operates
* How alarms and faults are handled
* How safety functions work
* How the system was tested
* What was actually installed and commissioned
* Which software version is the approved final version

---

# 2. Recommended Project Documentation Structure

Use a consistent project structure:

```text
PLC_Project/
│
├── 00_Project_Information/
│   ├── Project_Overview.md
│   ├── Revision_History.md
│   └── Project_Contacts.md
│
├── 01_Requirements/
│   ├── User_Requirements.md
│   ├── Functional_Requirements.md
│   └── Design_Assumptions.md
│
├── 02_Functional_Design/
│   ├── Functional_Description.md
│   ├── Control_Philosophy.md
│   ├── Sequence_of_Operation.md
│   ├── State_Machine.md
│   └── Cause_and_Effect.md
│
├── 03_Electrical/
│   ├── I_O_List.xlsx
│   ├── Electrical_Drawings/
│   ├── Panel_Layout/
│   ├── Terminal_Schedule.xlsx
│   └── Cable_Schedule.xlsx
│
├── 04_PLC/
│   ├── PLC_Architecture.md
│   ├── Tag_Naming_Convention.md
│   ├── Program_Structure.md
│   ├── PLC_Project/
│   └── PLC_Backups/
│
├── 05_HMI/
│   ├── HMI_Screens.md
│   ├── HMI_Tag_List.xlsx
│   └── HMI_Project/
│
├── 06_Network/
│   ├── Network_Architecture.md
│   ├── IP_Address_List.xlsx
│   └── Device_Configuration/
│
├── 07_Safety/
│   ├── Safety_Description.md
│   ├── Safety_Circuit/
│   └── Safety_Validation.md
│
├── 08_Testing/
│   ├── FAT.md
│   ├── SAT.md
│   ├── I_O_Test.md
│   └── Test_Results/
│
├── 09_Commissioning/
│   ├── Commissioning_Report.md
│   ├── Punch_List.md
│   └── Site_Modifications.md
│
├── 10_As_Built/
│   ├── As_Built_Drawings/
│   ├── Final_PLC/
│   ├── Final_HMI/
│   └── Final_Documentation/
│
└── README.md
```

The exact structure can be adapted to the company, customer, PLC platform, and project size.

---

# 3. Project Overview

Every project should start with a high-level description.

Example:

```text
Project Name: Automated Water Pumping System
Project Number: WP-2026-001
Customer: Example Industries
Site: Production Facility
PLC: Siemens S7-1200
HMI: Siemens KTP700
Network: PROFINET
Programming Software: TIA Portal
```

## System Purpose

Describe what the machine or process is designed to accomplish.

Example:

> The system automatically controls three water pumps based on storage tank level. The PLC controls pump starting, stopping, alternation, fault handling, and operator interaction through the HMI.

## Scope

Clearly state what is included and excluded.

### Included

* PLC programming
* HMI programming
* Pump control
* Level monitoring
* Alarm handling
* VFD communication
* Commissioning

### Excluded

* Mechanical installation
* Building electrical installation
* Upstream process equipment

---

# 4. Revision History

Maintain a revision history throughout the project.

| Revision | Date       | Author   | Description        |
| -------- | ---------- | -------- | ------------------ |
| Rev 00   | YYYY-MM-DD | Engineer | Initial release    |
| Rev 01   | YYYY-MM-DD | Engineer | FAT modifications  |
| Rev 02   | YYYY-MM-DD | Engineer | Site modifications |
| Rev 03   | YYYY-MM-DD | Engineer | As-built release   |

Never overwrite important engineering history.

---

# 5. Functional Description

The functional description explains **what the system does**, independently of the PLC programming language.

Example:

## Automatic Operation

1. Operator selects Auto mode.
2. PLC verifies that all required permissives are healthy.
3. PLC monitors tank level.
4. When the level reaches the start setpoint, the lead pump starts.
5. If demand continues, additional pumps start according to the configured sequence.
6. Pumps alternate based on operating hours.
7. If the active pump fails, the PLC generates an alarm and attempts to start the standby pump.
8. Pumps stop when the level reaches the stop setpoint.
9. Critical faults place the system into a safe state.

The functional description should be understandable to:

* Engineers
* Technicians
* Electricians
* Operators
* Maintenance personnel
* Customer representatives

---

# 6. Control Philosophy

Define the control philosophy before writing the PLC code.

Document:

* Operating modes
* Start conditions
* Stop conditions
* Permissives
* Interlocks
* Fault handling
* Automatic operation
* Manual operation
* Local/remote control
* Sequence behavior
* Recovery after power failure
* Reset behavior

Example:

```text
AUTO
    |
    +-- Permissives OK?
          |
          +-- YES --> Execute automatic sequence
          |
          +-- NO ---> Remain stopped / generate alarm
```

---

# 7. Operating Modes

Every machine should clearly define its operating modes.

Typical modes:

```text
OFF
MANUAL
AUTO
MAINTENANCE
FAULT
```

Document exactly what each mode allows.

Example:

| Mode        | Start Equipment | Automatic Sequence | Alarms |
| ----------- | --------------: | -----------------: | -----: |
| OFF         |              No |                 No |    Yes |
| MANUAL      |             Yes |                 No |    Yes |
| AUTO        |       Automatic |                Yes |    Yes |
| MAINTENANCE |      Restricted |                 No |    Yes |
| FAULT       |              No |                 No |    Yes |

---

# 8. I/O List

Maintain a complete I/O list.

| Address | Type | Tag           | Description               | Device       | Normal State |
| ------- | ---- | ------------- | ------------------------- | ------------ | ------------ |
| I0.0    | DI   | DI_EStop_OK   | Emergency circuit healthy | Safety relay | ON           |
| I0.1    | DI   | DI_Pump01_OL  | Pump 1 overload           | MCC          | ON           |
| I0.2    | DI   | DI_Pump02_OL  | Pump 2 overload           | MCC          | ON           |
| I0.3    | DI   | DI_Level_High | High level switch         | Tank         | OFF          |
| Q0.0    | DO   | DO_Pump01_Run | Pump 1 start command      | Contactor    | OFF          |
| Q0.1    | DO   | DO_Pump02_Run | Pump 2 start command      | Contactor    | OFF          |
| AI0     | AI   | AI_Tank_Level | Tank level                | Transmitter  | 4–20 mA      |

The I/O list should correspond to:

```text
Field Device
    ↓
Terminal
    ↓
PLC I/O
    ↓
PLC Tag
    ↓
Program Function
    ↓
HMI / Output
```

---

# 9. Tag Naming Convention

Use consistent names throughout the entire project.

Example:

```text
DI_    Digital Input
DO_    Digital Output
AI_    Analog Input
AO_    Analog Output

CMD_   Command
STS_   Status
ALM_   Alarm
FLT_   Fault
SP_    Setpoint
PV_    Process Value
FB_    Feedback
PERM_  Permissive
INTLK_ Interlock
```

Example tags:

```text
DI_Pump01_Overload
CMD_Pump01_Start
STS_Pump01_Running
FLT_Pump01_VFD
ALM_Pump01_Overload

SP_Tank_StartLevel
SP_Tank_StopLevel
PV_Tank_Level

PERM_Pump01_Start
INTLK_Pump01_Start
```

Avoid meaningless names such as:

```text
M100
M101
Temp1
Bit23
MotorX
```

unless they are required by the platform or legacy system.

---

# 10. PLC Program Architecture

The PLC program should have a deliberate structure.

Example:

```text
PLC Program
│
├── Main
│
├── Initialization
│
├── Safety
│
├── IO Mapping
│
├── Mode Control
│
├── Permissives
│
├── Interlocks
│
├── Equipment Control
│   ├── Pump 01
│   ├── Pump 02
│   └── Pump 03
│
├── Sequence Control
│
├── Analog Processing
│
├── Alarm Management
│
├── Communications
│
└── HMI Interface
```

The exact structure depends on the PLC platform.

The important principle is:

> Organize the software according to the machine/process architecture, not according to random programming convenience.

---

# 11. Equipment Control Blocks

For reusable equipment, create a consistent control structure.

For example, every pump could have:

```text
Pump_01
├── Start Command
├── Stop Command
├── Auto Mode
├── Manual Mode
├── Permissives
├── Interlocks
├── Running Feedback
├── Fault
├── Start Timeout
├── Runtime
└── Start Counter
```

Then Pump 02 and Pump 03 follow the same architecture.

This makes the program easier to:

* Read
* Debug
* Expand
* Test
* Maintain

---

# 12. Sequence / State Machine

Complex machines should have a documented sequence.

Example:

```text
IDLE
  |
  v
STARTING
  |
  v
RUNNING
  |
  v
STOPPING
  |
  v
IDLE
```

Define every transition.

Example:

## IDLE → STARTING

Requirements:

* Auto mode active
* Start request active
* E-stop healthy
* No critical fault
* Required permissives healthy

## STARTING → RUNNING

Requirements:

* Motor feedback received
* Start timer completed
* No motor fault

## STARTING → FAULT

Conditions:

* Start timeout
* Overload
* VFD fault
* Safety fault

---

# 13. Permissives and Interlocks

Clearly distinguish between them.

### Permissive

A condition that must be true **before equipment is allowed to start**.

Example:

```text
Pump_Start_Permissive =
    EStop_OK
    AND
    No_Overload
    AND
    Valve_Open
    AND
    Auto_Mode
```

### Interlock

A condition that prevents or stops operation because of a potentially unsafe or damaging condition.

Example:

```text
Pump_Run_Interlock =
    NOT_EStop
    OR
    Overload
    OR
    Critical_Process_Fault
```

Document these explicitly.

---

# 14. Analog Signals

Document every analog signal.

Example:

```text
Instrument: Tank Level Transmitter
Signal: 4–20 mA
PLC Raw Range: 0–27648
Engineering Range: 0–10 m
```

Document:

* Raw input range
* Engineering range
* Scaling formula
* Units
* Filtering
* High limit
* Low limit
* Sensor failure detection
* Out-of-range behavior

Example:

```text
4 mA  = 0 m
20 mA = 10 m
```

---

# 15. HMI Documentation

Document every HMI screen.

Example:

## Screen: Main Overview

Displays:

* Tank level
* Pump status
* System mode
* Active alarms
* System status

## Screen: Pump Control

Displays:

* Pump running status
* Fault status
* Auto/manual mode
* Start/stop command
* Runtime
* Start count

## Screen: Settings

Allows authorized users to change:

* Start setpoint
* Stop setpoint
* Start delay
* Stop delay
* Alarm limits

Document which PLC tags are connected to each HMI object.

---

# 16. Alarm Philosophy

Every alarm should have a defined:

```text
Cause
    ↓
Alarm
    ↓
Effect
    ↓
Operator Action
    ↓
Reset Condition
```

Example:

| Alarm                  | Cause             | Priority | Effect                 | Operator Action |
| ---------------------- | ----------------- | -------- | ---------------------- | --------------- |
| Pump 01 Overload       | Motor overload    | High     | Pump stopped           | Inspect motor   |
| High Tank Level        | Level above limit | High     | Additional pump starts | Check process   |
| Low Tank Level         | Level below limit | Medium   | Pump stopped           | Check supply    |
| VFD Communication Loss | Network failure   | High     | Pump unavailable       | Check network   |

Avoid alarms that don't provide useful information.

---

# 17. Cause & Effect Matrix

Create a cause-and-effect table for important system conditions.

| Condition      | Pump 1     | Pump 2     | Alarm        | System State |
| -------------- | ---------- | ---------- | ------------ | ------------ |
| Normal         | Run        | Standby    | None         | Auto         |
| Pump 1 Fault   | Stop       | Start      | Pump 1 Fault | Auto         |
| High Level     | Run        | Start      | High Level   | Auto         |
| Emergency Stop | Stop       | Stop       | E-Stop       | Safe         |
| PLC Fault      | Safe State | Safe State | PLC Fault    | Safe         |

The matrix should match the actual PLC implementation.

---

# 18. Safety Documentation

Safety-related functions must be documented separately from normal process control.

Document:

* Emergency stops
* Guard switches
* Safety relays
* Safety PLC
* Safety outputs
* Safe states
* Reset behavior
* Safety devices
* Safety validation

For each safety function, document:

```text
Hazard
↓
Safety Device
↓
Safety Logic
↓
Safety Output
↓
Final Safe State
```

Safety requirements should be designed and validated according to the standards applicable to the machine and jurisdiction.

---

# 19. Network Architecture

Document the industrial network.

Example:

```text
                Industrial Switch
                 /      |       \
                /       |        \
             PLC       HMI      VFD-01
                         \
                         VFD-02
```

Document:

| Device | IP Address    | Device Name | Function           |
| ------ | ------------- | ----------- | ------------------ |
| PLC    | 192.168.10.10 | PLC-01      | Controller         |
| HMI    | 192.168.10.20 | HMI-01      | Operator Interface |
| VFD-01 | 192.168.10.31 | VFD-01      | Pump 1             |
| VFD-02 | 192.168.10.32 | VFD-02      | Pump 2             |

Also document:

* Subnet
* Gateway
* VLAN if applicable
* Protocol
* Device names
* Communication parameters
* PLC/HMI connections

---

# 20. Electrical Documentation

Include or reference:

* Power distribution drawings
* Control circuit drawings
* PLC wiring
* I/O wiring
* Terminal schedules
* Panel layout
* Cable schedules
* Motor circuits
* VFD wiring
* Instrumentation
* Safety circuits

A technician should be able to trace a signal from the field device to the PLC.

---

# 21. FAT — Factory Acceptance Test

Before delivery or site commissioning, test the system systematically.

Example:

## Test 001 — Digital Input

**Test:** Activate Pump 01 overload.

**Expected Result:**

* PLC detects overload.
* Pump 01 stops.
* Pump 01 fault is displayed.
* Alarm is generated.
* Standby pump becomes available if configured.

**Result:** PASS / FAIL

**Tested By:**

**Date:**

**Comments:**

---

# 22. FAT Test Categories

Test at minimum:

* Digital inputs
* Digital outputs
* Analog inputs
* Analog outputs
* Motor controls
* VFD controls
* Automatic sequence
* Manual operation
* Permissives
* Interlocks
* Alarms
* HMI controls
* HMI indications
* Communications
* Fault recovery
* Power failure recovery
* Safety functions

Record actual results rather than simply marking everything as tested.

---

# 23. SAT — Site Acceptance Test

SAT confirms that the system works correctly **in the actual installation**.

Test:

* Field wiring
* Sensors
* Motors
* Valves
* Network
* HMI
* PLC
* Process sequence
* Safety systems
* Customer requirements

Record:

```text
Test
Expected Result
Actual Result
Pass/Fail
Technician
Engineer
Customer
Date
Comments
```

---

# 24. Commissioning Documentation

Maintain a commissioning report.

Include:

* Project name
* Site
* Date
* PLC version
* HMI version
* Hardware configuration
* Tests performed
* Problems found
* Modifications made
* Outstanding issues
* Final approval

---

# 25. Punch List

Track incomplete items.

| ID    | Issue                     | Responsible | Status | Due Date   |
| ----- | ------------------------- | ----------- | ------ | ---------- |
| P-001 | Pump 2 feedback incorrect | Electrical  | Open   | YYYY-MM-DD |
| P-002 | HMI alarm text change     | Controls    | Closed | YYYY-MM-DD |
| P-003 | Network cable replacement | Electrical  | Open   | YYYY-MM-DD |

Don't rely on memory or informal messages for commissioning issues.

---

# 26. Backup Strategy

Always maintain backups of:

* PLC project
* HMI project
* VFD parameters
* Safety program
* Network configuration
* Electrical drawings
* Recipe/configuration data
* PLC firmware information

Example:

```text
Backups/
├── PLC/
├── HMI/
├── VFD/
├── Safety/
├── Network/
└── Drawings/
```

Never assume the PLC currently running in the machine is the same version as the file on your laptop.

---

# 27. Version Control

Use meaningful versions.

Example:

```text
Rev 00
Initial development

Rev 01
FAT corrections

Rev 02
Customer modifications

Rev 03
Site commissioning modifications

Rev 04
Final as-built release
```

Use filenames such as:

```text
WaterPlant_PLC_Rev04_2026-08-16
WaterPlant_HMI_Rev04_2026-08-16
WaterPlant_Drawings_Rev04_2026-08-16
```

Avoid:

```text
FINAL
FINAL2
FINAL_NEW
FINAL_REAL
FINAL_USE_THIS_ONE
```

---

# 28. As-Built Documentation

After commissioning, update the documentation to reflect what is **actually installed**.

The final package should represent the real system, not merely the original design.

The as-built package should contain:

* Final electrical drawings
* Final I/O list
* Final PLC program
* Final HMI program
* Final network configuration
* Final VFD parameters
* Final safety documentation
* Final test results
* Final revision history

---

# 29. Troubleshooting Documentation

Create troubleshooting guides for common failures.

Example:

## Pump Does Not Start

Check in this order:

```text
1. Is the system in AUTO or MANUAL?
        ↓
2. Is a start command present?
        ↓
3. Are all permissives satisfied?
        ↓
4. Is an interlock active?
        ↓
5. Is the overload healthy?
        ↓
6. Is the VFD healthy?
        ↓
7. Is the PLC output active?
        ↓
8. Is the contactor/VFD receiving the command?
        ↓
9. Is motor feedback present?
```

This turns your documentation into a practical maintenance tool.

---

# 30. Engineering Rules of Thumb

### Rule 1 — Document the WHY

Don't only document:

> `Q0.0 turns Pump 1 ON.`

Document:

> Pump 1 starts when the automatic sequence requires additional pumping capacity and all pump permissives are satisfied.

---

### Rule 2 — Names should explain themselves

Prefer:

```text
CMD_Pump01_Start
```

over:

```text
M100.3
```

---

### Rule 3 — Keep logic modular

If you have ten identical pumps, don't create ten completely different programming structures.

Use a consistent equipment-control architecture.

---

### Rule 4 — Separate command, status, fault, and feedback

For example:

```text
CMD_Pump01_Start
STS_Pump01_Running
FLT_Pump01
FB_Pump01_Running
```

These are not the same thing.

---

### Rule 5 — Document assumptions

If your program assumes:

> Valve must be open before pump starts.

Write it down.

Hidden assumptions become commissioning problems.

---

### Rule 6 — Design for the next engineer

Ask:

> "If I leave this company tomorrow, can another engineer understand this system?"

If the answer is no, the documentation isn't finished.

---

# 31. Minimum Professional Deliverables

For a small PLC project, the minimum documentation package should contain:

```text
[ ] Project Overview
[ ] Functional Description
[ ] I/O List
[ ] Electrical Drawings
[ ] PLC Hardware Configuration
[ ] PLC Program Structure
[ ] Tag Naming Convention
[ ] Network Configuration
[ ] HMI Documentation
[ ] Alarm List
[ ] Cause & Effect
[ ] Safety Description
[ ] FAT Results
[ ] SAT Results
[ ] Commissioning Report
[ ] As-Built Drawings
[ ] Final PLC Backup
[ ] Final HMI Backup
[ ] Revision History
```

For a large industrial project, expand this into a formal engineering document set.

---

# 32. Final Engineering Checklist

Before declaring the project complete, verify:

* [ ] Requirements are documented.
* [ ] Functional description matches the actual process.
* [ ] I/O list matches the PLC configuration.
* [ ] Electrical drawings match the installation.
* [ ] PLC tags are clearly named.
* [ ] PLC program is structured logically.
* [ ] Operating modes are documented.
* [ ] Permissives are documented.
* [ ] Interlocks are documented.
* [ ] Sequence/state machine is documented.
* [ ] Analog scaling is documented.
* [ ] HMI screens are documented.
* [ ] Alarms have defined causes and responses.
* [ ] Cause & effect has been verified.
* [ ] Safety functions have been validated.
* [ ] Network configuration is documented.
* [ ] FAT has been completed.
* [ ] SAT has been completed.
* [ ] Punch-list items are closed or formally accepted.
* [ ] Final PLC backup exists.
* [ ] Final HMI backup exists.
* [ ] VFD parameters are backed up.
* [ ] Drawings are marked as-built.
* [ ] Revision history is complete.
* [ ] Final documentation has been released.

---

# 33. Professional Standard

The goal of PLC documentation is not to create paperwork for its own sake.

The goal is to create a **technical record of the system**.

A well-documented PLC project should allow another engineer to answer five questions quickly:

1. **What is this machine/process supposed to do?**
2. **How is it physically connected?**
3. **How does the PLC control it?**
4. **What happens when something goes wrong?**
5. **How do I safely modify, troubleshoot, test, or restore it?**

If the documentation answers those five questions clearly, you are documenting the project like a professional automation engineer.

---

# 34. Recommended Project Workflow

Use this workflow for future PLC projects:

```text
REQUIREMENTS
     ↓
FUNCTIONAL DESCRIPTION
     ↓
CONTROL PHILOSOPHY
     ↓
I/O LIST
     ↓
ELECTRICAL DESIGN
     ↓
PLC HARDWARE CONFIGURATION
     ↓
NETWORK CONFIGURATION
     ↓
PLC SOFTWARE ARCHITECTURE
     ↓
HMI DESIGN
     ↓
PLC PROGRAMMING
     ↓
HMI PROGRAMMING
     ↓
SIMULATION / OFFLINE TESTING
     ↓
FAT
     ↓
SITE INSTALLATION
     ↓
SAT
     ↓
COMMISSIONING
     ↓
PUNCH LIST
     ↓
AS-BUILT UPDATE
     ↓
FINAL BACKUP
     ↓
PROJECT RELEASE
```

**This workflow is the core reference to follow when starting a new PLC project.**
