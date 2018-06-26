Welcome to the nionswift-instrumentation-kit wiki!

# Interim Instructions

## Execute Code

Execute code using the Run Script facility:

[Running Interactive Scripts](http://nionswift.readthedocs.io/en/latest/python_interactive.html#python-interactive)

## Access a STEM controller

This code is deprecated, but necessary for now. New instructions will be provided soon.

```
from nion.swift.model import HardwareSource
stem = HardwareSource.HardwareSourceManager().get_instrument_by_id("autostem_controller")
```

## Access Ronchigram and EELS cameras:

```
ronchigram = stem.ronchigram_camera
eels = stem.eels_camera
```

## Adjust an AS2 control.

Passing values to SetValAndConfirm: the 1.0 refers to confirmation; 1.0 is nominal value; 3000 is ms to wait to reach that value, this function will return as soon as value has reached target value.

The possible control values are available by examining AS2 controls and variables. All units are SI unless otherwise specified in AS2.

```
energy_ev = stem.TryGetVal("DriftTubeLoss")
stem.SetValAndConfirm("DriftTubeLoss", energy_ev + offset, 1.0, 3000)
```

