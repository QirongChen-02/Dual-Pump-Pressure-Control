# Dual-Pump Pressure Control

**Studio 5000 Logix Designer • Ladder Logic • Ignition Perspective • OPC UA**

This simulation project coordinates two variable-speed pumps on a common discharge header. A pressure controller generates a shared speed reference. Separate sequencing logic decides when to request the second pump. The operator view exposes requests, commands and simulated feedback so the sequence can be inspected one signal at a time.

![Automatic mode with both simulated run feedbacks active](docs/auto_mode.jpg)

## What to look at

| Scenario | Evidence in the project |
| --- | --- |
| [Off](docs/overview.jpg) | Both run commands are inactive. The symbols display speed targets, which can stay nonzero while stopped. |
| [Manual](docs/manual_mode.jpg) | The two speed targets are 73% and 61%. Each pump has its own start and stop controls. |
| [Automatic](docs/auto_mode.jpg) | Both run commands and both simulated feedback indicators are on. Both targets show 99%. |
| [High pressure](docs/high_Pressure_Alarm.jpg) | At 631.25 kPa, the high-pressure and common alarm indicators are red. Both run commands are off. The simulated feedback switches are still on. |

These are snapshots of different operating states. The pressure input and run feedbacks are simulated independently. The screenshots do not establish settling time, overshoot or physical motor response.

## Control sequence

- **Input.** PT101 maps 4–20 mA linearly to 0–1,000 kPa. The signal-validity window is 3.6–21 mA. Scaling runs only while the signal is valid.
- **Lead pump.** After Auto is enabled, pressure below 480 kPa sets the P01 request. That request holds while Auto remains enabled.
- **Lag pump.** With the lead pump requested and its feedback present, pressure below 460 kPa and PID speed reference at or above 70% must persist for 5 s before P02 is requested.
- **Lag release.** With both feedbacks present in enabled Auto, pressure at or above 490 kPa and PID speed reference at or below 40% must persist for 10 s to remove the P02 request.
- **Pressure loop.** The 250 ms periodic task executes PIC101. Its update time is 0.25 s. The exported setpoint is 500 kPa. The PID instruction uses proportional and integral action with zero derivative gain. The running speed target is limited to 30–99%. The final speed reference is zero when the VFD run command is off.
- **Diagnostics.** A 5 s command-without-feedback timer latches a failure for each pump. System trips include a high-pressure threshold of 600 kPa, an invalid pressure signal, an unhealthy tank level or an unhealthy emergency-stop input. The logic models the input status only.

## Files and review path

| File | What it contains |
| --- | --- |
| [Main ladder report](docs/Dual_Pump_PLC_Logic.pdf) | Continuous task, R01 through R08 |
| [PID ladder report](docs/PID_Control_Logic.pdf) | Periodic task, R09 |
| [Controller export](PLC/Dual_Pump_PID_Control_V2.L5X) | Readable Studio 5000 v35 controller export, configured target 1756-L81E |
| [Ignition tags](Ignition/tags.json) | OPC mappings that reference the device name `Dual_Pump_PLC` |
| [Project files](Ignition/) | Perspective project export and tag definitions |

For a quick review, start with the screenshots and ladder reports. To reproduce the project, use a compatible isolated Logix simulation environment and Ignition Gateway with Perspective. The project export and tags are separate. The Overview view uses the `default` provider. The OPC device connection must exist in the local environment. Check tag quality before testing. Keep the simulator controls isolated from physical equipment.

## Open checks for V2

1. Review the Stop Auto value binding against its event script. The two paths in the export refer to different commands. Verify both command bits in simulation.
2. Confirm how the P02 symbol should display the interval between command and feedback. Its current expression uses the command alone when there is no pump alarm.
3. Label speed targets separately from final VFD references. Neither value measures shaft speed.

This portfolio project uses simulated inputs. No field commissioning, safety certification, automatic lead rotation or measured process performance is claimed.
