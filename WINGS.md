# Wings and Advanced Wings

Airframe Excelence 0.11.21 for Flyout 0.2504.

In Flyout Mod Manager 2.1, open the full Manager ZIP. Select Helper, Wings and its optional child **Advanced Wings**. To add the child later with the smaller ZIP, first verify that Helper and Wings are both on this exact build. A missing or mismatched parent disables the extension. The original seven devices remain in Wings.

## Using the wing panel

Select the stock wing. Set the leading and trailing edges independently. With Advanced Wings installed you can also set **Upper surface**. The options live on the wing and do not add items to the Parts palette. Select the corresponding edge for its flight input bindings. Spoiler inputs belong to the main wing. Editor previews do not command a flight.

| Wings | Operation |
| --- | --- |
| Fowler flap | Move the carriage along its tracks. Toggle the fairings underneath. |
| Junkers flap | Set the stand-off below the wing and the extra travel of its exposed arms. |
| Gouge flap | Follow the curved guide as the lower leaf moves aft and down. |
| Split flap | The lower skin rotates down on exposed pivots. |
| Helldiver dive brake | Raise flap preview by itself. Then raise the separate brake preview. The upper leaf follows brake alone. The lower leaf takes the larger command. Perforations are optional. |
| Krueger flap | Inspect the secondary folding lip as the lower panel turns forward. |
| Leading-edge slot | Adjust travel and extra gap while checking the minimum clearance from the fixed nose. |

| Advanced Wings | Control and behavior |
| --- | --- |
| Double-slotted Fowler | Secondary panel begins extending at 45% of actuator stroke with a linear curve. |
| Triple-slotted Fowler | Two additional panels start at 30% and 62% with a linear curve. |
| Zap flap | At 100% travel the sliding hinge compensates for the shortening of the projected chord. |
| Variable camber flap | Assign a signed input. Positive lowers the trailing edge and negative gives reflex. |
| Split drag rudder | Yaw opens both leaves on the selected side. Brake applies to both wings. Invert yaw if required. |
| Droop nose | The leading skin bends while the rear seam stays fixed. |
| Automatic slats | Set start and full angle of attack. Manual deployment can demand more opening. Automatic mode uses local incidence and one degree of return hysteresis. |
| Spoiler / Spoileron | Select Upper surface. Brake opens both sides. Spoileron adds differential roll. Adjust hinge, chord and span. Invert roll when necessary. |

## Tuning

- Deployment and retraction speeds use percent of full stroke per second. 50%/s takes two seconds. Zero follows the processed input. Legacy single Fowler and Junkers files with both rates at zero retain their original actuator limits. Native input speed can also limit motion.
- Linear, Smooth and Progressive shape the stroke. Preview sliders set the displayed position directly.
- Travel and gap are fractions of the movable edge chord, except for Zap compensation. A slat may move further to clear the fixed nose. Junkers stand-off remains visible when closed.
- Mechanical, Hydraulic and Hidden control the linkage detail. Choose one to six actuator stations. Only track devices support fairings. The flexible droop skin has no exposed mechanism.
- Detail hardware is hidden at distance and in shape edit mode. The moving surface and flight calculation stay active.
- Multiple Fowler panels share one Flyout lifting element and a weighted camber correction. The upper panel adds estimated drag and lift loss. These are game approximations. Validate handling in flight.

## Rounded slat profile

**Leading-edge slot** in Wings and **Automatic slats** in Advanced Wings use the same curved fixed nose. Its forward tip sits about 30% of the way up the exposed section. The upper lip of the moving slat extends farther aft than the lower lip. Both surfaces follow the local profile at the wing root and tip, including oblique ends. Existing aircraft use this shape automatically.

At rest, the original leading-edge mesh is visible. During deployment the rail adds the clearance needed for the two curved skins to pass each other. **Gap** adds space beyond that minimum. The existing controls and automatic incidence thresholds still apply.

To check the profile, view a mirrored pair from the tip. Start with zero extra gap. Slowly move from closed through 20% and 50% to fully extended, then return to closed. Look for an uninterrupted curved nose under the longer upper lip. Repeat with the normal gap and confirm the closed wing matches its original outline.

## How spoilers affect the aircraft

Select **Spoiler** for symmetrical braking or **Spoileron** to add roll control. Assign brake and roll on the main wing.

- The additional drag and lift reduction build up smoothly. Full deployment gives the same steady drag for the same speed, air density, area and deflection.
- Each panel can remove only a fraction of its wing's positive lift. If the wing reports no positive lift, the panel adds drag alone. Panel area, span coverage and deflection also limit the loss.
- Both sides use the aircraft's airflow. The added force acts along the body's lateral line through its centre of mass at the panel's span station. This keeps the roll lever of a spoileron while removing the pitch lever of the extra force. Flyout continues to calculate the wing's own forces and pitching moment.
- For a flight check, keep throttle and trim constant, deploy both panels, hold briefly and retract. Test roll separately with Spoileron. In MelonLoader/Latest.log, the [AE Spoiler] entries report panel area and input binding, then a few samples of drag, available positive lift and applied lift loss per panel.

## Quick flight check

1. Save a copy of a mirrored wing aircraft. Start with Automatic slats, Double-slotted Fowler and Spoileron on the same pair. Check retracted seams, partial deployment and both extremes.
2. Reload the copy. Verify the input bindings, shape handles, gap and opposite roll response. Inspect both wings in the editor and again in a ground test.
3. In flight, test brake, roll, then both. Check slat response when crossing each incidence threshold in both directions. Compare the same camera and aircraft before and after the change.
4. Switch to split drag rudders and test each yaw direction. Check both Helldiver preview controls separately. Try negative camber and a tapered droop nose.
5. Keep a backup when changing the installed modules. With the expansion off, the saved extension field is retained by Helper. Native rigs may still be visible. Replacing an edge deliberately replaces its configuration.
