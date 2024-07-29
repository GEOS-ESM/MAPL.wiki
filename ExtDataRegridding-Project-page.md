# Regridding Cases and Current Source Code
## Model Levels to Model Levels

[SJ Code in GMAO_Shared](https://github.com/GEOS-ESM/GMAO_Shared/blob/main/GMAO_hermes/m_mapz.F#L688)

## Model Levels to Fixed Pressure (Heights)

## Fixed Pressure (Heights) to Model Levels

# File Metadata Proposal or What We are Looking For

For this I will attempt to follow what the CF convention says

# User Has Said No Regridding

# User Allows Regridding
First we must find the coordinate variable (i.e. a variable with a name matching a dimension) that corresponds to the vertical dimension. [According to the CF conventions](https://cfconventions.org/Data/cf-conventions/cf-conventions-1.11/cf-conventions.html#vertical-coordinate), such a variable will be either have `units` of pressure (height) OR the presents of the `positive` attribute. Therefore the first step is to identify this variable if it exists.