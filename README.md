# Savanna Trees Model

This base model simulates the growth behavior of trees in the Savanna ecosystem of the Kruger National Park (KNP) and the Bushbuckridge Municipality. It was developed as part of the EMSAfrica project.

The model is used as a submodule of the [Bushbuckridge Firewood Collection Model](https://github.com/MARS-Group-HAW/model-knp-elephant) and the [KNP Elephant Model](https://github.com/MARS-Group-HAW/model-bbr-firewood-collection).

## Literature

Lenfers, U.A., Ahmady-Moghaddam, N., Glake, D., Ocker, F., Weyl, J., Clemen, T., 2022. Modeling the Future Tree Distribution in a South African Savanna Ecosystem: An Agent-Based Model Approach. Land 11, 619. [https://doi.org/10.3390/land11050619](https://doi.org/10.3390/land11050619)

Lenfers, U.A., Weyl, J., Clemen, T., 2018. Firewood collection in South Africa: Adaptive behavior in social-ecological models. Land 7, 97. [https://doi.org/10.3390/land7030097](https://doi.org/10.3390/land7030097)

## Requirements

.NET SDK 10.0 or later.

## Running the model

```
./run.sh
```

or, equivalently:

```
cd model/Starter
dotnet run -sm ../../config.json --project Starter.csproj
```

`-sm` points at the scenario configuration (`config.json`), which controls the simulated time span,
climate scenario, and tree population input. Output is written as CSV (`Tree.csv`, `Rafiki.csv`) into
the working directory the command was run from.

## Known Limitations

`config.json` currently ships with two placeholder inputs, needed for the model to run at all but not
calibrated to real data — simulation output should not be treated as scientifically valid until these
are replaced:

- The `HerbivorePressureLayer` mapping (`percentageOfTrees`, `damageMultiplier`) uses arbitrary
  placeholder values.
- `model_input/tree_bushbuckridge_test_ha_raster.asc` (the `TreeRaster` layer) is a uniform
  "everywhere is valid" grid with no real death-zone geometry.

## Availability Disclaimer

Because of file size limits, we can no longer provide model box deployments for different architectures. Please contact [thomas.clemen@haw-hamburg.de](mailto:thomas.clemen@haw-hamburg.de) to receive a download link.
