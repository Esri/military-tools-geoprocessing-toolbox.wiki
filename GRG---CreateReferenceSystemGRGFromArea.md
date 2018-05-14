# CreateReferenceSystemGRGFromArea

## Test Case Name

GRGCreateReferenceSystemGRGFromAreaTestCase

## Test Case Location

https://github.com/Esri/military-tools-geoprocessing-toolbox/blob/dev/utils/test/grg_tests/GRGCreateReferenceSystemGRGFromAreaTestCase.py

### Tests 

### Test 1

#### Test Name 

testCreateReferenceSystemGRGFromArea_GZD

#### Test Description

Test of CreateReferenceSystemGRGFromArea with Grid Zone Designator(GZD) Option. Compares the tool output with a previous known good run of the tool.

#### Example Test Command

```
grid_size = "GRID_ZONE_DESIGNATOR"

arcpy.CreateReferenceSystemGRGFromArea_mt(inputArea,
"MGRS",
grid_size,
outputGrid,
"ALLOW_LARGE_GRIDS")
```

#### CHECKS

##### Check 1

Does the tool output match the expected value and is the output feature class created?
 
##### Check 2

Does the output grid feature class match the previous known good run dataset: 
`military-tools-geoprocessing-toolbox\testdata\Results.gdb\CompareGZD`
