# sCO2 recompression cycle benchmark

A [ThermoWave](https://github.com/karimialii/ThermoWave) model of a full
recompression supercritical-CO2 Brayton cycle, checked directly against a
published exergy analysis:

> M. Penkuhn and G. Tsatsaronis, *Exergoeconomic analyses of different sCO2
> cycle configurations*, The 6th International Symposium — Supercritical
> CO2 Power Cycles, Pittsburgh, PA, March 27-29, 2018.

This benchmark implements the paper's configuration **(c), the
"Recompression, recuperated sCO2 cycle"** (Figure 1c) — every published
number quoted here is read from the paper's own **Table 5(c)** (stream
data) and **Table 6(c)** (exergy results).

Built as a genuinely closed loop (no `Source`/`Sink`): `Junction`'s free
split fraction sizes the recompression splitter itself, closed by a
`Controller` matching the merge point's two inlet temperatures — the real
design rule that mixing streams at different temperatures destroys exergy
for no benefit. `Pump`/`SteamTurbine`'s entropy-based physics (not the
ideal-gas `SimpleCompressor`/`SimpleTurbine` relation) is what real-fluid
compression/expansion needs this close to CO2's critical point.

![Cycle diagram](assets/cycle.svg)

**Result:** component exergetic efficiencies land within a few points of
the paper throughout, with the residual gaps tracking directly to the
paper's own Table 2 motor/generator/mechanical efficiencies (which
ThermoWave's pure-shaft `Pump`/`SteamTurbine` don't model) rather than to
any modeling error:

![Component exergetic efficiency comparison](assets/exergy_comparison.png)

**Full write-up** (the mass-flow back-derivation, the two-stage
continuation story, and the full component-by-component comparison) is on
Read the Docs:
https://thermowave.readthedocs.io/en/latest/benchmark/sco2_recompression/sco2_recompression_benchmark.html

## Running it

```bash
pip install thermowave[coolprop]
python sco2_recompression_benchmark.py
```

Regenerate the plots in `assets/` (also needs the `plot` extra):

```bash
pip install thermowave[coolprop,plot]
python plot_results.py
```

## License

MIT, see [LICENSE](LICENSE).
