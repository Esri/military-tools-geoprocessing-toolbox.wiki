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
Feature: Creating GRG from area with random inputs from 100,500 meters

  With the known random inputs for height and width of a GRG we can understand what the   perimter area of the grid will be and the numeric values for each cell

  Scenario: Test the output of a GRG from area
    Given random cell width and cell heights from 100 - 500 menters 
    We can 
		does output exist
		test the perimter area and 
    		sequential numeric value for the feature class


#### Example Test Command

```
arcpy.mt.CreateGRGFromArea(r"military-tools-geoprocessing-toolbox\testdata\MilitaryToolsTestData.gdb\GRGInputAO", 500, 500, "Meters", "Upper-Left", "Alpha-Numeric", "-", r"scratch.gdb\area_grg")
```

#### CHECKS

##### Check 1

Does the tool output match the expected value and is the output feature class created?
 
##### Check 2 - Not inplace anymore due to other changes. Commeted out, but left just in case we can implement this check later on.

Is the expected number of features created?

##### Check 3

Check the size of the grids that have been created using the
        assertLessEqual. Comparing this to the cellwidth and height times 2.
        If the number returned  is less than 1 the test passes.This is used
        because of the percision of the field does not produce the exact number

Notes:
   each row shape length = (2 x width) + (2 x height)
   each row shape area = width x height

##### Check 4

Check #4 Check to see if all the correct numeric labels have been
        created. This is tested by comparing the numbers to objectID to the
        number sin the Grid attribute.


#### Future Test Ideas

Add bad test case of using a line
Randomly check for start points of labels and label types