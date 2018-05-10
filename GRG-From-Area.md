### GRG FROM AREA
#### Test1
arcpy.mt.CreateGRGFromArea(r"C:\Users\dere5261\Documents\GitHub\military-tools-geoprocessing-toolbox\testdata\MilitaryToolsTestData.gdb\GRGInputAO", 500, 500, "Meters", "Upper-Left", "Alpha-Numeric", "-", r"C:\Users\dere5261\Documents\ArcGIS\Projects\MyProject15\scratch.gdb/area_grg")
###### CHECK:
Is fc created?
 
   each row shape length = (2 x width) + (2 x height)
   each row shape area = width x height

Does value in Grid field match the Label Properties type

#### Test2
arcpy.mt.CreateGRGFromArea(r"C:\Users\dere5261\Documents\GitHub\military-tools-geoprocessing-toolbox\testdata\MilitaryToolsTestData.gdb\GRGInputAO", 500, 500, "Meters", "Upper-Left", "Numeric", "-", r"C:\Users\dere5261\Documents\ArcGIS\Projects\MyProject15\scratch.gdb\area_grg2")
###### CHECK:
Is fc created?
 
   each row shape length = (2 x width) + (2 x height)
   each row shape area = width x height

Does value in Grid field match the Label Properties type

#### Test3 (expected bad results)
arcpy.mt.CreateGRGFromArea(r"C:\Users\dere5261\Documents\GitHub\military-tools-geoprocessing-toolbox\testdata\MilitaryToolsTestData.gdb\GRGInputAO", 0, 0, "Meters", "Upper-Left", "Numeric", "-", r"C:\Users\dere5261\Documents\ArcGIS\Projects\MyProject15\scratch.gdb\area_grg")
###### CHECK:
Does the tool validate properly to prevent running?


*add bad test case of using a line