---
name: haltech-tuning
description: Use the Haltech tuning guides to investigate GM TBI fuel delivery, transient enrichment, speed density, injector timing, idle, spark and O2 feedback. Cross-check D8 and 7427 behavior against firmware and logs.
---

# Tuning research workflow

Read the [guide index](references/haltech.md) and select the entries that fit the symptom. Follow the original links for details. Use Haltech to frame a hypothesis. Establish what the target controller does from its own code, definitions and measurements.

## Start with the evidence

1. Identify the controller, operating system, image hash, calibration, logging definition, hardware and fuel. Keep 7060 donor D8, D8 on 7427 and factory 7427 $31 evidence separate.
2. State the observed symptom, operating conditions, target and actual signal. Label each input as measured, decoded, assumed or calculated. Preserve units and time basis.
3. Check sensor scaling, timing reference, active fuel mode, trim state and logging cadence. Compare repeatable steady windows before using transitions to infer base fueling.
4. For a firmware claim, trace input producer, fixed-point scale, interpolation, branch condition, saturation, state lifetime and output write. Give addresses for the actual image. A similar name in another ECU is only a lead.
5. Report a test that could disprove the explanation. Keep suggested calibrations separate from measured findings. Do not copy Haltech constants into GM tables.

## Choose the comparison

| Symptom | Compare first | What would change the interpretation |
| --- | --- | --- |
| Rich or unstable idle | Matched MAP and rpm with voltage, shot width, request rate, spark and IAC | A shift with voltage at constant load points toward injector characterization or measurement error. |
| Lean tip-in | Same starting throttle, MAP, rpm and coolant temperature at several opening rates | Error present before throttle movement also needs a steady-state explanation. |
| Miss after starting | Prime, cranking, transition to run and elapsed time at matched temperature | Clean initial firing followed by trouble points toward the handoff or post-start period. |
| O2 hunting | Commanded fuel, delayed lambda, loop admission, INT and BLM | Oscillation with feedback disabled needs an explanation outside the active feedback loop. |
| Async pulses at steady idle | Base pool, enrichment pool, sync request and dispatch counter deltas | A retained width with no new dispatches is historical state. Check sampling gaps. |

## Reusable calculations

Use absolute pressure in kPa, displacement in liters, temperature in kelvin and VE as a fraction. These are physical checks for a four-stroke engine. A PCM may implement an equivalent calculation with combined constants.

```python
air_g_cycle = 1000 * map_kpa * displacement_l * ve / (287.05 * charge_k)
air_g_s = air_g_cycle * rpm / 120
target_afr = stoich_afr * target_lambda
fuel_mg_cycle = 1000 * air_g_cycle / target_afr
effective_ms_each_cycle = fuel_mg_cycle / (injectors * flow_mg_ms)
```

The last line assumes equal injector sharing, known differential pressure and linear effective flow. Divide by shots per injector per cycle only after verifying the firing pattern. Check short-pulse mass delivery separately. Without independent airflow, temperature and fuel characterization, a wideband reading cannot uniquely identify physical VE.

### Worked distinction for D8

Haltech's async percentage concerns **enrichment**. On a D8 port, determine whether base demand can also reach the async path. For example, in D8 7427 V6 R4 the code around $AA7D adds scaled base demand to $0208. At $AAA9 it reads that pool and adds $01F1. At $5A00 the logging hook counts requests. Verify these addresses before applying them to another image.

For two samples in a continuous interval, first resolve counter wrap and reject resets. Use cumulative requested time in milliseconds and elapsed wall time in seconds.

```python
rate_hz = new_requests / elapsed_s
mean_ms = added_ms / new_requests if new_requests else None
requested_pct = added_ms / (10 * elapsed_s)
```

Example with 974 requests and 1269.8047 ms over 36.897 s yields 26.398 requests/s, 1.304 ms per request and 3.4415% requested time. These numbers describe the PCM request stream. Verify injector pairing and actual on-time electrically. A zero enrichment pool at sampled instants cannot rule out an addition and release between samples.

## Return a reproducible answer

Include the source article link, the scope of the comparison, the relevant firmware or log evidence, one worked calculation when useful, unresolved assumptions and the next discriminating measurement. If the original source changes, update the [index](references/haltech.md) with the new review date.
