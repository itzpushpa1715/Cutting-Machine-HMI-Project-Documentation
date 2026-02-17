# Cutting Machine HMI Project Documentation

## Overview
This project implements an operator interface for a cutting machine located in laboratory E102 at JAMK University of Applied Sciences. The HMI is designed for a Siemens KTP700 PN Basic panel (6AV2 123-2GB03-0AX0) and communicates with a Siemens S7-1200 PLC (CPU 1214C). The application allows the operator to control the machine's work sequences, monitor its status, view alarms, and perform maintenance tasks. The project fulfills the requirements of the first mandatory learning assignment as described in `Palautettava_harj_1.pdf`.

## System Requirements
- **HMI Panel**: Siemens KTP700 PN Basic (6AV2 123-2GB03-0AX0)
- **PLC**: Siemens S7-1200 CPU 1214C DC/DC/DC
- **Software**: TIA Portal (latest version with simulator support)
- **Communication**: PROFINET

## HMI Structure
All screens share a common **Template** containing:
- JAMK logo (upper left)
- Date/Time (upper right)
- Screen selection dropdown (symbolic I/O field with text list)

Screen hierarchy:
Root Screen
├── Operate Screen
├── Alarm Screen
└── Maintenance Screen


## Screens

### Root Screen
- Navigation buttons to Operate, Alarm, and Maintenance screens.
- Welcome message: "Welcome to HMI_1 (KTP700 Basic+ PN)!"

![Root Screen](images/Root_Screen.PNG)

### Operate Screen
- **Start button** – starts the sequence.
- **Emergency Stop button** – stops execution immediately.
- **Numeric field for setpoint** – sets total pieces to cut (1–10).
- **Numeric field for actual count** – displays finished pieces.
- **Step indicator** – symbolic I/O field showing current step (text list).
- Additional buttons: STOP, Completed Task, navigation.

![Operate Screen](images/Operator_Screen.PNG)

### Alarm Screen
- **Alarm View** – shows time, date, status, text, and class.
- **Acknowledge** button(s).
- **Back** button.
- Global alarm indicator on template.

![Alarm Screen](images/Alram_Screen.PNG)

### Maintenance Screen
- **User Management View** – login, user administration.
- **Reset button** – resets errors (protected for Maintenance group).
- **Analog pressure indicator** – supply pressure with analog alarm.
- Additional maintenance functions (as designed).

![Maintenance Screen](images/Maintainance_Screen.PNG)

## Global Keys
Configured with icons/pictures:
- **Home** – navigate to Root screen.
- **Shut Down** – shutdown HMI runtime.
- **Change Language** – toggle between English and another language.

## Tags and Addressing
HMI tags are linked to PLC data block `HMI_tags [DB1]`:

| HMI Tag Name      | PLC Address    | Data Type | Description                |
|-------------------|----------------|-----------|----------------------------|
| `HMI_Start`       | DB1.DBX0.1     | Bool      | Start sequence             |
| `HMI_Stop`        | DB1.DBX0.2     | Bool      | Stop (normal)              |
| `HMI_Estop`       | DB1.DBX0.2     | Bool      | Emergency stop             |
| `HMI_Reset`       | DB1.DBX0.3     | Bool      | Reset after error          |
| `HMI_count_SP`    | DB1.DBW2       | UInt      | Setpoint (pieces)          |
| `HMI_Count_PV`    | DB1.DBW4       | UInt      | Actual pieces cut          |
| `HMI_Step_no`     | DB1.DBW6       | UInt      | Current step (0–6)         |
| `HMI_PI-1`        | DB1.DBD8       | Real      | Supply pressure (bar)      |
| `HMI_Alarms[0..15]`| DB1.DBX12.0–13.7 | Bool array | Alarm bits                 |

## Alarms Configuration
Discrete alarms (from `Discrete_alarms_Tag.PNG`):

| ID | Alarm Text                | Trigger Address    | Class  |
|----|---------------------------|--------------------|--------|
| 1  | Step 1 Timeout Error      | %DB1.DBX12.0       | Errors |
| 2  | Step 2 Timeout Error      | %DB1.DBX12.1       | Errors |
| 3  | Step 3 Timeout Error      | %DB1.DBX12.2       | Errors |
| 4  | Step 4 Timeout Error      | %DB1.DBX12.3       | Errors |
| 5  | Step 5 Timeout Error      | %DB1.DBX12.4       | Errors |
| 6  | Step 6 Timeout Error      | %DB1.DBX12.5       | Errors |
| 7  | Manual E Stop Error       | %DB1.DBX12.6       | Errors |
| 8  | HMI E Stop Error          | %DB1.DBX12.7       | Errors |

All alarms appear in the Alarm View with time, date, and text.

## User Management
- **User Group**: "Maintenance" created.
- **User**: `pushpa` (password visible in screenshots) added to Maintenance group.
- **Reset button** on Maintenance screen is restricted to this group.

## Language Support
- Two languages (English + another).
- Language switch via global key or screen dropdown.
- Text lists used for all dynamic texts.

## Implementation Notes
- The provided PLC project (`HMI_H1_PLC`) contained bugs (incorrect timer presets, missing reset logic, addressing inconsistencies) which were identified and fixed.
- All HMI tags are correctly linked to the PLC.
- Alarm indicator on template shows active alarms on any screen.
- Screen selection dropdown uses text list (screen numbers 0–3 mapped to screen names).

## How to Use
1. Open the TIA Portal project archive.
2. Download to the HMI/PLC or simulate.
3. Navigate from Root screen.
4. On Operate screen, set number of pieces and press Start.
5. Monitor step and count.
6. View/acknowledge alarms on Alarm screen.
7. Maintenance personnel log in to reset errors and monitor pressure.

## Files Included
- `HMI_Project.Zap16` – Archived TIA Portal project (HMI + PLC)
- `images/` – Screenshots of all HMI screens and key PLC blocks
- `README.md` – This documentation

## Assessment
All requirements from `Palautettava_harj_1.pdf` are met:
- Screen hierarchy with template.
- Root, Operate, Alarm, Maintenance screens with required elements.
- Global keys.
- Alarm view with acknowledgment and global indicator.
- User management with protected reset.
- Analog pressure display with alarm.
- Numeric fields for setpoint and actual count.
- Step indicator with text list.
- JAMK logo, date/time, screen selector on all screens.

*Tested in simulation and on laboratory equipment (E102).*
