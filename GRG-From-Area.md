# GRG FROM AREA

## Test Case Name

GRGCreateGRGFromAreaTestCase

## Test Case Description

Test the GP Tool:
Military Tools (Toolbox) | Gridded Reference Graphic (Toolset) | CreateGRGFromArea (Tool) 

## Test Case Location

https://github.com/Esri/military-tools-geoprocessing-toolbox/blob/dev/utils/test/grg_tests/GRGCreateGRGFromAreaTestCase.py

### Tests 

### Test 1

#### Test Name 

testGRGAreaGRG

#### Test Description

A basic test of CreateGRGFromArea. Calls GRG with an input area and check that the output matches the expected values given the input parameters

#### Example Test Command

```
arcpy.mt.CreateGRGFromArea(r"military-tools-geoprocessing-toolbox\testdata\MilitaryToolsTestData.gdb\GRGInputAO", 500, 500, "Meters", "Upper-Left", "Alpha-Numeric", "-", r"scratch.gdb\area_grg")
```

#### CHECKS

##### Check 1

Does the tool output match the expected value and is the output feature class created?
 
##### Check 2

Is the expected number of features created?

##### Check 3

Check the perimeter length and area of each feature - is it the expected value?

Notes:
   each row shape length = (2 x width) + (2 x height)
   each row shape area = width x height

##### Check 4

Does value in Grid field match the Label Properties type? (Alpha-Numeric)

### Test 2

#### Test Name 

testGRGAreaGRG_NumericLabels

#### Test Description

A basic test of CreateGRGFromArea. Calls GRG with an input area and check that the output matches the expected values given the input parameters. Same as testGRGAreaGRG but checks that numeric grid labels are produced

#### Example Test Command

```
arcpy.mt.CreateGRGFromArea(r"military-tools-geoprocessing-toolbox\testdata\MilitaryToolsTestData.gdb\GRGInputAO", 500, 500, "Meters", "Upper-Left", "Numeric", "-", r"scratch.gdb\area_grg2")
```

#### CHECKS

##### Check 1

Does the tool output match the expected value and is the output feature class created?
 
##### Check 2

Is the expected number of features created?

##### Check 3

Check the perimeter length and area of each feature - is it the expected value?

Notes:
   each row shape length = (2 x width) + (2 x height)
   each row shape area = width x height

##### Check 4

Does value in Grid field match the Label Properties type? (Numeric)


### Test 3

#### Test Name 

testGRGAreaGRG_BadInputs

#### Test Description

Does the tool validate properly handle bad inputs, stop running, and provide a meaningful error?
Bad Inputs: 
1. Feature Class That Does Not Exist
2. Grid Sizes <= 0

#### Example Test Command

```
arcpy.mt.CreateGRGFromArea(r"Feature-Class-That-Does-Not-Exist", 0, 0, "Meters", "Upper-Left", "Numeric", "-", r"scratch.gdb\area_grg")
```
#### CHECKS

##### Check 1

Does the tool validate properly to prevent running?


___

#### Future Test Ideas

Add bad test case of using a line