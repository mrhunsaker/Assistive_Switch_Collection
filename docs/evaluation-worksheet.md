# Assistive switch evaluation worksheet

Use this worksheet to compare catalog entries against a specific access need. It is a structured review aid, not a clinical assessment or a safety certification. Confirm all technical details in the upstream project's current documentation.

## 1. Identify the access task

- Intended device or software to control:
- Required action(s): select, scan, navigate, type, activate, call for assistance, etc.
- User's reliable movement or access site:
- Positioning and mounting constraints:
- Expected use environment:
- Required portability and setup time:

## 2. Characterize the input

| Dimension | Questions to answer |
|---|---|
| Activation method | Mechanical press, touch, proximity, sip-and-puff, motion, or another method? |
| Activation force/travel | Is the force, range of motion, and release behavior sustainable and reliable? |
| Target size | Can the user activate it without frequent accidental contact? |
| Feedback | Is there tactile, auditory, visual, or software feedback? Is feedback accessible to the user? |
| Latching/release | Does the switch activate on press, release, hold, or toggle? |
| Repeat behavior | Does a held input repeat, remain active, or generate one event? |
| Mounting | Can it be positioned securely at the required angle and location? |

## 3. Check the interface and host compatibility

For an interface or switch-controlled device, verify:

- physical connector and electrical signaling (for example, 3.5 mm contact closure, USB HID, BLE HID, relay, or network control);
- number of independent inputs and whether simultaneous inputs are supported;
- keycodes, gamepad buttons, or other output events;
- host operating-system and assistive-access compatibility;
- pairing, reconnection, latency, and behavior after power loss;
- whether configuration requires a companion app, administrator rights, or firmware tools.

Do not infer compatibility merely because a project advertises itself as USB or Bluetooth. Test with the actual host, assistive-access feature, and target application.

## 4. Hardware, safety, and maintainability

Review the upstream bill of materials, wiring diagrams, voltage/current requirements, enclosure, strain relief, battery/charging design, and any exposed conductors or moving parts. Check for heat, sharp edges, pinch points, accidental activation, cleaning requirements, and failure modes. For battery-powered devices, follow the manufacturer's charging and battery-safety instructions.

Confirm whether replacement parts, source CAD, firmware, and build instructions are available. Determine who can repair or reconfigure the device after deployment.

## 5. License and redistribution

Record the exact license from the upstream repository and any separate licenses for CAD, firmware, documentation, or bundled libraries. Check whether commercial use, modification, or redistribution is restricted. A catalog-level license field may be abbreviated or stale; the upstream license file controls.

## 6. Functional test record

Before regular use, document a test with the intended host and setup:

| Test | Result / notes |
|---|---|
| Every input activates the intended event | |
| Release/reset behavior is correct | |
| Held input does not cause unintended repeats | |
| No input crosstalk or false activation | |
| Disconnect/reconnect behavior is acceptable | |
| Battery/power behavior is acceptable | |
| Mount remains stable in normal use | |
| User can activate reliably over a representative session | |
| Host switch-access scanning/action mapping is correct | |

Retest after changing firmware, mounting, host settings, or the user's access position.

## 7. Record the decision

- Project name and upstream URL:
- Upstream revision/release tested:
- Hardware revision:
- Firmware version:
- Host device and operating-system version:
- Assistive-access feature and configuration:
- Test date and tester:
- Known limitations:
- Decision and rationale:

Keep this record with the local service documentation. Do not publish user-identifiable assessment information in the public catalog or issue tracker.
