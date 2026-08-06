# Cross-slip runtime parameters

The force-based cross-slip modules (`ForceBasedSerial` and `ForceBasedParallel`)
use three numerical constants that were previously hardcoded. They are now
optional global parameters, settable from the python state dictionary:

```python
state["csthetacrit"] = 10.0     # critical screw angle, in degrees
state["csnoisefactor"] = 1e-7
state["csweightfactor"] = 1.0
```

| Key              | Meaning | Default |
|------------------|---------|---------|
| `csthetacrit`    | Maximum deviation from perfect screw orientation (degrees) for a node's segments to be considered for cross-slip | `-1` = crystal default: 2.0° (FCC), 0.5° (BCC) |
| `csnoisefactor`  | Sets the force threshold `noiseFactor * MU * burgSize * areamin / seglen` that the cross-slip plane force projection must exceed | `1e-5` |
| `csweightfactor` | Weight applied to the primary-plane force projection in the comparison: cross-slip requires `f_csplane > weightFactor * f_primary + threshold` | `1.0` |

Notes:

- `csthetacrit` applies to whichever crystal is active (a single override for
  both FCC and BCC); a negative value keeps the crystal-dependent default.
- Defaults are unchanged from the previously hardcoded values, so existing
  simulations are unaffected.
- The parameters live in the global `Params` struct (`src/params.h`) and are
  read by `src/cross_slip_types/cross_slip_serial.cpp` and
  `cross_slip_parallel.h`.
