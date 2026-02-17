# Cutting Machine HMI Project

## TIA Portal HMI Application for Siemens KTP700 Panel

---

### 📋 Project Overview

This **Human-Machine Interface (HMI) application** was developed for a cutting machine located in laboratory E102 at JAMK University of Applied Sciences. The project serves as the first mandatory learning assignment in the automation engineering curriculum.

The application provides a complete operator interface for controlling, monitoring, and maintaining an industrial cutting machine through a **Siemens KTP700 Basic PN panel** connected to an **S7-1200 PLC**.

---

### 🎯 Key Features

| Feature | Description |
|---------|-------------|
| **Machine Control** | Start/stop sequence execution with emergency stop functionality |
| **Production Counting** | Set total pieces (1-10) and track completed pieces in real-time |
| **Step Visualization** | Clear indication of current machine step (0-6) with text descriptions |
| **Alarm Management** | Comprehensive alarm system with time-stamped history and acknowledgment |
| **User Administration** | Role-based access with Maintenance group for protected operations |
| **Pressure Monitoring** | Real-time supply pressure display with analog alarm limits |
| **Multilingual Support** | Interface available in English, Finnish, and Swedish |

---

### 🖥️ Screen Structure

All screens share a common template featuring:
- JAMK logo (upper left)
- Date/time display (upper right)
- Screen navigation dropdown

#### Root Screen
- Navigation hub to all main screens
- Welcome message

![Root Screen](images/Root_Screen.PNG)

#### Operate Screen
- Start button
- Emergency stop
- Setpoint input (1-10 pieces)
- Actual count display
- Step indicator with text list

![Operate Screen](images/Operator_Screen.PNG)

#### Alarm Screen
- Alarm view with time, date, status, text
- Acknowledge functionality
- Global alarm indicator on all screens

![Alarm Screen](images/Alram_Screen.PNG)

#### Maintenance Screen
- User management view
- Protected reset button (Maintenance group only)
- Analog pressure indicator with alarm

![Maintenance Screen](images/Maintainance_Screen.PNG)

---

### 🔧 Technical Details

**Hardware:**
- HMI: Siemens KTP700 Basic PN (6AV2 123-2GB03-0AX0)
- PLC: Siemens S7-1200 CPU 1214C DC/DC/DC
- Communication: PROFINET

**Software:**
- Siemens TIA Portal (latest version)
- WinCC for HMI development
- FBD for PLC programming

**Tags and Addressing:**
- Dedicated data block `HMI_tags [DB1]` for HMI-PLC communication
- Real-time data exchange for start/stop, counters, step numbers, pressure values
- 16 alarm bits for various error conditions

| HMI Tag Name | PLC Address | Data Type | Description |
|--------------|-------------|-----------|-------------|
| `HMI_Start` | DB1.DBX0.1 | Bool | Start sequence |
| `HMI_Stop` | DB1.DBX0.2 | Bool | Stop (normal) |
| `HMI_Estop` | DB1.DBX0.2 | Bool | Emergency stop |
| `HMI_Reset` | DB1.DBX0.3 | Bool | Reset after error |
| `HMI_count_SP` | DB1.DBW2 | UInt | Setpoint (pieces) |
| `HMI_Count_PV` | DB1.DBW4 | UInt | Actual pieces cut |
| `HMI_Step_no` | DB1.DBW6 | UInt | Current step (0-6) |
| `HMI_PI-1` | DB1.DBD8 | Real | Supply pressure (bar) |
| `HMI_Alarms[0..15]` | DB1.DBX12.0-13.7 | Bool array | Alarm bits |

---

### ⚠️ Alarm Configuration

| ID | Alarm Text | Trigger Address | Class |
|----|------------|-----------------|-------|
| 1 | Step 1 Timeout Error | %DB1.DBX12.0 | Errors |
| 2 | Step 2 Timeout Error | %DB1.DBX12.1 | Errors |
| 3 | Step 3 Timeout Error | %DB1.DBX12.2 | Errors |
| 4 | Step 4 Timeout Error | %DB1.DBX12.3 | Errors |
| 5 | Step 5 Timeout Error | %DB1.DBX12.4 | Errors |
| 6 | Step 6 Timeout Error | %DB1.DBX12.5 | Errors |
| 7 | Manual E Stop Error | %DB1.DBX12.6 | Errors |
| 8 | HMI E Stop Error | %DB1.DBX12.7 | Errors |

All alarms appear in the Alarm View with time, date, and acknowledgment capability.

![Alarm Configuration](images/Discrete_alarms_Tag.PNG)

---

### 👥 User Management

- **Maintenance Group**: Created with specific access rights
- **User**: `pushpa` (password protected) assigned to Maintenance group
- **Protected Functions**: Reset button restricted to authorized users only

![User Management](images/Adminstartion_Maintainace_Screen.PNG)

---

### 🌍 Language Support

The interface supports three languages:
- 🇬🇧 English
- 🇫🇮 Finnish
- 🇸🇪 Swedish

Language switching via global key or screen dropdown with text lists for all dynamic content.

---

### 🛠️ Implementation Notes

The provided PLC project contained several bugs that were identified and fixed:
- Incorrect timer presets in sequence steps
- Missing reset logic
- Addressing inconsistencies

All fixes were implemented to ensure reliable machine operation.

**PLC Program Structure:**
- Main OB1 with network control
- FC1: Cylinder Control
- FC2: Sequence Control
- DB1: HMI Tags
- OB100: Startup organization block

![PLC Network](images/Main_OB1_Network_1.PNG)
![Sequence Control](images/Sequenec_FC2_Network_1.PNG)

---

### 📁 Project Files

- `HMI_Project.zap16` - Complete TIA Portal project archive (compatible with TIA Portal V16+)
- `/images` - Screen captures of all HMI screens and PLC blocks
- `README.md` - Project documentation
- `Palautettava_harj_1.pdf` - Original assignment instructions

---

### 🚀 How to Use

1. **Restore the project**: In TIA Portal, go to Project → Retrieve and select `HMI_Project.zap16`
2. **Open the project**: Navigate to the restored project folder
3. **Configure hardware**: Verify HMI and PLC device configurations match your hardware
4. **Download to devices**: 
   - Compile the project
   - Download to PLC (ensure correct IP addressing)
   - Download to HMI panel
5. **Run simulation**: Alternatively, use the built-in simulator for testing

---

### 🎓 Learning Outcomes

This project demonstrated proficiency in:
- Industrial HMI design principles
- PLC-HMI communication
- Alarm and event management
- User administration and security
- Multilingual interface development
- Troubleshooting and debugging
- Technical documentation

---

### 📅 Completion Date

February 2026

---

### 👨‍💻 Author

**Pushpa Koirala**  
Automation Engineering Student  
JAMK University of Applied Sciences

---

### 📄 License

This project is created for educational purposes as part of JAMK University curriculum.

---

*Developed for JAMK University of Applied Sciences - Automation Engineering Program*
