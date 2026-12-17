# Haltech tuning guide index for GM TBI work

Reviewed 2026-12-17 • 26 official Haltech articles • [Original entry point](https://support.haltech.com/portal/en/kb/articles/tuning)

Use the first column to open the vendor guide. The middle column summarizes the documented concept. The last column gives independent checks for GM analysis. Haltech covers multiple products and software generations. Confirm the applicable product and verify GM implementation separately.

## Find a starting point

- [Instrumentation and timing](#instrumentation-and-timing)
- [Air and mixture](#air-and-mixture)
- [Fuel delivery](#fuel-delivery)
- [Start and idle](#start-and-idle)
- [Feedback and learning](#feedback-and-learning)
- [Transient fueling](#transient-fueling)

## Instrumentation and timing

| Guide and search terms | Haltech concept | GM question or check |
| --- | --- | --- |
| [Datalog](https://support.haltech.com/portal/en/kb/articles/datalog)<br>Logging • sampling | Recording conditions determine which events appear in the data. | Keep raw timestamps, channel units, definition revision and counter widths. Reject resets or unresolvable wraps before calculating rates. |
| [Wideband O2 Sensors explained](https://support.haltech.com/portal/en/kb/articles/wideband-o2-sensors-explained)<br>Wideband • UEGO • oxygen | Exhaust oxygen is the basis of mixture feedback. | Check controller curve, signal return, ADC conversion and display agreement. Misfire or air entering the exhaust can leave oxygen that resembles lean combustion. |
| [Calibrating Ignition Timing](https://support.haltech.com/portal/en/kb/articles/calibrating-ignition-timing-7-4-2020)<br>Timing light • reference | Calibrate the relationship between commanded advance and actual crank angle. | Establish true reference, operating mode and bypass state. Follow the applicable GM service procedure before interpreting a discrepancy. |
| [Ignition Bypass](https://support.haltech.com/portal/en/kb/articles/ignition-bypass)<br>GM HEI • EST • bypass | The ignition module and ECU can control timing in different operating states. | Identify REF input, bypass command and EST output separately. Use the exact wiring diagram and ROM for polarity and transition criteria. |
| [Knock Control](https://support.haltech.com/portal/en/kb/articles/knock)<br>Knock • ESC • retard | Detected knock can trigger a timing reduction. | Check sensor, conditioning, event detection, eligibility and applied retard. A zero count alone cannot establish knock-free operation. |

## Air and mixture

| Guide and search terms | Haltech concept | GM question or check |
| --- | --- | --- |
| [Tuning with VE (Volumetric Efficiency)](https://support.haltech.com/portal/en/kb/articles/tuning-with-ve-volumetric-efficiency)<br>VE • speed density • MAP | Estimate fresh air from displacement, absolute pressure, temperature and filling efficiency. | Check whether VE is a fraction, percent or scaled byte. A calibrated VE may also absorb sensor or injector error. |
| [Tuning Base Tables](https://support.haltech.com/portal/en/kb/articles/tuning-base-tables)<br>Base fueling • BPC | Table units depend on the selected fueling method. | Identify the D8 variables entering the pulse-width calculation before treating a table as a duration. Keep one base VE table. |
| [Air Temp Correction](https://support.haltech.com/portal/en/kb/articles/air-temp-correction)<br>IAT • charge temperature | Temperature compensation can already be present before a separate correction table. | Trace the existing multiplier first. Without an IAT channel, treat charge temperature as uncertain. Coolant alone does not measure it. |
| [Target Lambda](https://support.haltech.com/portal/en/kb/articles/target-lambda)<br>AFR • lambda • fuel blend | The target mixture participates in fuel demand. | Track the actual target used by the computation, the fuel stoichiometric ratio and the display reference separately. |

## Fuel delivery

| Guide and search terms | Haltech concept | GM question or check |
| --- | --- | --- |
| [Fuel Pressure Sensor](https://support.haltech.com/portal/en/kb/articles/fuel-pressure)<br>Fuel pressure • regulator | Pressure data helps explain changes in injector delivery. | Use fuel inlet pressure minus local nozzle pressure. An above-blade TBI outlet can see a different pressure from manifold MAP. Record gauge reference and rated differential. |
| [Injector Dead Time](https://support.haltech.com/portal/en/kb/articles/injector-dead-time)<br>Offset • battery voltage | The electrical command includes time when flow has not reached its steady rate. | Compare mass per shot versus command duration at several voltages. A fixed software bias alone cannot establish mechanical opening delay. |
| [Short Pulse Width Adder](https://support.haltech.com/portal/en/kb/articles/short-pulse-width-adder)<br>Minimum PW • nonlinearity | A short shot may need a duration correction beyond the linear injector model. | Look for errors that track individual pulse length at constant average load. Check for a mode transition first. Avoid applying offset twice to a measured curve. |

## Start and idle

| Guide and search terms | Haltech concept | GM question or check |
| --- | --- | --- |
| [Fuel Prime Pulse](https://support.haltech.com/portal/en/kb/articles/fuel-prime-pulse)<br>Prime • synchronization | The described prime event is tied to initial synchronized cranking. | Distinguish pump prime, key-on fuel and the first REF-driven injector event. Verify each independently on the GM system. |
| [Fuel Cranking](https://support.haltech.com/portal/en/kb/articles/cranking)<br>Crank • no-start | Recurring cranking demand has its own operating region after the initial shot. | Correlate REF presence, voltage sag, RPM, cranking command and entry to run. Retrieve actual admission conditions from the matched ROM. |
| [Post Start Correction](https://support.haltech.com/portal/en/kb/articles/post-start-correction)<br>After-start • warmup | Post-start compensation can depend on temperature and elapsed run time. | Compare the same coolant temperature at different run times. Check the final correction after the transient ends. |
| [Tuning for Idle (fuel)](https://support.haltech.com/portal/en/kb/articles/tuning-for-idle-fuel)<br>Idle • rich stumble | At idle a small pulse change can represent a large fraction of fuel demand. | Compare matched RPM and MAP windows with stable timing, voltage and air control. Check shot rate as well as width. |
| [Tuning For Idle (ignition)](https://support.haltech.com/portal/en/kb/articles/tuning-for-idle-ignition)<br>Idle spark • torque | Local spark slope can help oppose idle speed changes. | Plot commanded timing against speed error and check measured timing. Watch for spark transitions that reinforce an oscillation. |
| [Idle Control](https://support.haltech.com/portal/en/kb/articles/idle-control)<br>IAC • idle return | Idle regulation uses actuators to bring speed toward a target. | Compare idle entry, target, actual rpm, IAC position, limits, spark and load. A step count is not a calibrated airflow. |

## Feedback and learning

| Guide and search terms | Haltech concept | GM question or check |
| --- | --- | --- |
| [O2 Control](https://support.haltech.com/portal/en/kb/articles/o2-control-fuel)<br>Closed loop • INT | Feedback compares the selected oxygen signal with a target and produces a temporary correction. | Log admission state, sensor readiness, target and correction direction. A logged wideband can be independent of the feedback sensor. |
| [Long Term Fuel Trim](https://support.haltech.com/portal/en/kb/articles/long-term-fuel-trim)<br>Learning • BLM | Persistent adaptation can shift the fuel command after repeated observations. | Check learn enable, cell, neutral encoding and retention. A frozen learned value can remain active. Trace the actual multiply before inferring its effect. |

## Transient fueling

| Guide and search terms | Haltech concept | GM question or check |
| --- | --- | --- |
| [Tuning](https://support.haltech.com/portal/en/kb/articles/tuning)<br>Tip-in • transient tuning | Establish warm steady fueling first. Separate event size, delivery timing, persistence and temperature dependence. | Use repeated small and larger openings at matched starting conditions. Compare onset and recovery separately before checking cold response. |
| [Transient Throttle](https://support.haltech.com/portal/en/kb/articles/transient-throttle)<br>TPS • MAP • AE | Changing throttle produces an interval in which airflow and manifold pressure are still changing. | Separate TPS-led and MAP-led corrections in code. Compare matched initial load and rpm before comparing response. |
| [Delta Load](https://support.haltech.com/portal/en/kb/articles/delta-load)<br>Delta load • time base | This guide measures throttle change across 10 ms. | Use the actual elapsed time. A 200 ms scan cannot recover a 10 ms peak. Trace the internal sampling interval and filter. |
| [Asynchronous vs. Synchronous Enrichment](https://support.haltech.com/portal/en/kb/articles/asynchronous-vs-synchronous-enrichment-7-4-2020)<br>Async • sync • dispatch | Haltech can deliver enrichment by adding a pulse or increasing a scheduled pulse. | D8 can accumulate base demand as well. Check base and enrichment pools separately, then count new requests. Async activity alone cannot identify AE. |
| [Transient Throttle Disenrich](https://support.haltech.com/portal/en/kb/articles/disenrich)<br>Lift-off • decel • DFCO | Throttle closure can call for a reduction in delivered fuel. | Separate partial correction, complete fuel cut and restart. Check fuel-cut flags and resumption timing before attributing a lean sample to VE. |
| [MAP Prediction / Fuel Film Model](https://support.haltech.com/portal/en/kb/articles/fuel-film-model-map-prediction)<br>Wall wetting • transport | The predictive model combines pressure forecasting and fuel storage as an alternative transient strategy. | Test lag and fuel storage hypotheses separately. Do not assume a GM fuel pool stores liquid film mass or that both algorithms are installed. |

## Keep the reference current

When adding a guide, open the canonical article, check the product family, record the review date and add a short original interpretation. Link to the upstream article for its tables and figures. Recheck the article before relying on a product-specific setting. For a GM claim, cite the exact ROM revision and instruction path or measurement separately.
