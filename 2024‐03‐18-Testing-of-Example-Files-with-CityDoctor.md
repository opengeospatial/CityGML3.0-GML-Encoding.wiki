Using the CityDoctorValidation-3.13.1-lin.zip from https://transfer.hft-stuttgart.de/gitlab/citydoctor/citydoctorreleases/-/tree/master/CityDoctorValidation/3.13.1, a batch script with the following contents was executed to run CityDoctor over all CityGML files contained in the [examples](https://github.com/opengeospatial/CityGML3.0-GML-Encoding/tree/main/resources/examples) folder of this repository.

The output is on a [separate](./resources/20240318_outputlog.txt) page.

Note that the `echo` statement is placed after each CityDoctorValidation call so that any long message from a Java Exception can be easily associated with the CityGML file that caused the Exception.

Note also that folders named `Basic examples` and  `Real-world examples` have been renamed `Basic-examples` and `Real-world-examples` respectively. This is to avoid spaces in filenames on the commandline interface.

```sh
java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Dynamizer/Building_CityGML3.0_with_Dynamizer_and_SensorConnection_V2.gml -config testConfigWithStreaming.yml -xmlReport ./output/Dynamizer/Building_CityGML3.0_with_Dynamizer_and_SensorConnection_V2.xml

echo END of parsing ./examples/Dynamizer/Building_CityGML3.0_with_Dynamizer_and_SensorConnection_V2.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Dynamizer/Building_CityGML3.0_with_Dynamizer_and_SensorConnection_V1.gml -config testConfigWithStreaming.yml -xmlReport ./output/Dynamizer/Building_CityGML3.0_with_Dynamizer_and_SensorConnection_V1.xml

echo END of parsing ./examples/Dynamizer/Building_CityGML3.0_with_Dynamizer_and_SensorConnection_V1.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Dynamizer/Building_CityGML3.0_with_Dynamizer_and_inline_Timeseries.gml -config testConfigWithStreaming.yml -xmlReport ./output/Dynamizer/Building_CityGML3.0_with_Dynamizer_and_inline_Timeseries.xml

echo END of parsing ./examples/Dynamizer/Building_CityGML3.0_with_Dynamizer_and_inline_Timeseries.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/XLink-examples/1_SimpleBuilding/CityGML_2.gml -config testConfigWithStreaming.yml -xmlReport ./output/XLink-examples/1_SimpleBuilding/CityGML_2.xml

echo END of parsing ./examples/XLink-examples/1_SimpleBuilding/CityGML_2.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/XLink-examples/1_SimpleBuilding/CityGML_3.gml -config testConfigWithStreaming.yml -xmlReport ./output/XLink-examples/1_SimpleBuilding/CityGML_3.xml

echo END of parsing ./examples/XLink-examples/1_SimpleBuilding/CityGML_3.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/XLink-examples/2_SimpleBuilding_Roof_Overhangs/CityGML_2.gml -config testConfigWithStreaming.yml -xmlReport ./output/XLink-examples/2_SimpleBuilding_Roof_Overhangs/CityGML_2.xml

echo END of parsing ./examples/XLink-examples/2_SimpleBuilding_Roof_Overhangs/CityGML_2.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/XLink-examples/2_SimpleBuilding_Roof_Overhangs/CityGML_3.gml -config testConfigWithStreaming.yml -xmlReport ./output/XLink-examples/2_SimpleBuilding_Roof_Overhangs/CityGML_3.xml

echo END of parsing ./examples/XLink-examples/2_SimpleBuilding_Roof_Overhangs/CityGML_3.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/XLink-examples/3_Building_With_Nested_Features/CityGML_2.gml -config testConfigWithStreaming.yml -xmlReport ./output/XLink-examples/3_Building_With_Nested_Features/CityGML_2.xml

echo END of parsing ./examples/XLink-examples/3_Building_With_Nested_Features/CityGML_2.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/XLink-examples/3_Building_With_Nested_Features/CityGML_3.gml -config testConfigWithStreaming.yml -xmlReport ./output/XLink-examples/3_Building_With_Nested_Features/CityGML_3.xml

echo END of parsing ./examples/XLink-examples/3_Building_With_Nested_Features/CityGML_3.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/XLink-examples/5_Building_with_Building_Installation/CityGML_2.gml -config testConfigWithStreaming.yml -xmlReport ./output/XLink-examples/5_Building_with_Building_Installation/CityGML_2.xml

echo END of parsing ./examples/XLink-examples/5_Building_with_Building_Installation/CityGML_2.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/XLink-examples/5_Building_with_Building_Installation/CityGML_3.gml -config testConfigWithStreaming.yml -xmlReport ./output/XLink-examples/5_Building_with_Building_Installation/CityGML_3.xml

echo END of parsing ./examples/XLink-examples/5_Building_with_Building_Installation/CityGML_3.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/XLink-examples/4_Cross-Top-Level-XLink/CityGML_2.gml -config testConfigWithStreaming.yml -xmlReport ./output/XLink-examples/4_Cross-Top-Level-XLink/CityGML_2.xml

echo END of parsing ./examples/XLink-examples/4_Cross-Top-Level-XLink/CityGML_2.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/XLink-examples/4_Cross-Top-Level-XLink/CityGML_3.gml -config testConfigWithStreaming.yml -xmlReport ./output/XLink-examples/4_Cross-Top-Level-XLink/CityGML_3.xml

echo END of parsing ./examples/XLink-examples/4_Cross-Top-Level-XLink/CityGML_3.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Versioning/Basic-examples/CityGML_3.0_example_Version_Management_using_XLinks.gml -config testConfigWithStreaming.yml -xmlReport ./output/Versioning/Basic-examples/CityGML_3.0_example_Version_Management_using_XLinks.xml

echo END of parsing ./examples/Versioning/Basic-examples/CityGML_3.0_example_Version_Management_using_XLinks.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Versioning/Basic-examples/historicalSuccession_CityGML_3.0_LOD2_Versioning.gml -config testConfigWithStreaming.yml -xmlReport ./output/Versioning/Basic-examples/historicalSuccession_CityGML_3.0_LOD2_Versioning.xml

echo END of parsing ./examples/Versioning/Basic-examples/historicalSuccession_CityGML_3.0_LOD2_Versioning.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Core/LocalCRS_CityGML3.gml -config testConfigWithStreaming.yml -xmlReport ./output/Core/LocalCRS_CityGML3.xml

echo END of parsing ./examples/Core/LocalCRS_CityGML3.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/ADE-examples/Test-ADE/industrial_building_dataset_v3.gml -config testConfigWithStreaming.yml -xmlReport ./output/ADE-examples/Test-ADE/industrial_building_dataset_v3.xml

echo END of parsing ./examples/ADE-examples/Test-ADE/industrial_building_dataset_v3.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/ADE-examples/Urban-Planning-ADE/53394517_bldg_6697_2_op_CityGML2.gml -config testConfigWithStreaming.yml -xmlReport ./output/ADE-examples/Urban-Planning-ADE/53394517_bldg_6697_2_op_CityGML2.xml

echo END of parsing ./examples/ADE-examples/Urban-Planning-ADE/53394517_bldg_6697_2_op_CityGML2.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/ADE-examples/Urban-Planning-ADE/53394517_bldg_6697_2_op_CityGML3.gml -config testConfigWithStreaming.yml -xmlReport ./output/ADE-examples/Urban-Planning-ADE/53394517_bldg_6697_2_op_CityGML3.xml

echo END of parsing ./examples/ADE-examples/Urban-Planning-ADE/53394517_bldg_6697_2_op_CityGML3.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Transportation/Basic-examples/Road_over_Bridge_CityGML3.0_LOD2_with_CityObjectRelations.gml -config testConfigWithStreaming.yml -xmlReport ./output/Transportation/Basic-examples/Road_over_Bridge_CityGML3.0_LOD2_with_CityObjectRelations.xml

echo END of parsing /examples/Transportation/Basic-examples/Road_over_Bridge_CityGML3.0_LOD2_with_CityObjectRelations.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Transportation/Basic-examples/ParkingGarage_CityGML3.0_LOD2_with_CityObjectRelations_and_XLinks.gml -config testConfigWithStreaming.yml -xmlReport ./output/Transportation/Basic-examples/ParkingGarage_CityGML3.0_LOD2_with_CityObjectRelations_and_XLinks.xml

echo END of parsing ./examples/Transportation/Basic-examples/ParkingGarage_CityGML3.0_LOD2_with_CityObjectRelations_and_XLinks.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Transportation/Real-world-examples/CityGML_3.0_transportation_data_from_OpenDRIVE/CityGML3.0_Transportation_from_OpenDRIVE.gml -config testConfigWithStreaming.yml -xmlReport ./output/Transportation/Real-world-examples/CityGML_3.0_transportation_data_from_OpenDRIVE/CityGML3.0_Transportation_from_OpenDRIVE.xml

echo END of parsing ./examples/Transportation/Real-world-examples/CityGML_3.0_transportation_data_from_OpenDRIVE/CityGML3.0_Transportation_from_OpenDRIVE.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD0-EPSG25832.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD0-EPSG25832.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD0-EPSG25832.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD1-EPSG25832.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD1-EPSG25832.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD1-EPSG25832.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD2-EPSG25832.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD2-EPSG25832.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD2-EPSG25832.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD3-EPSG25832.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD3-EPSG25832.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD3-EPSG25832.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_and_garage_LOD2-EPSG25832.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv3/Building_and_garage_LOD2-EPSG25832.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_and_garage_LOD2-EPSG25832.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD1-LocalEngineeringCRS.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD1-LocalEngineeringCRS.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD1-LocalEngineeringCRS.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD0-EPSG25832.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD0-EPSG25832.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD0-EPSG25832.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD1-EPSG25832.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD1-EPSG25832.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD1-EPSG25832.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD2-EPSG25832.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD2-EPSG25832.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD2-EPSG25832.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD3-EPSG25832.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD3-EPSG25832.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD3-EPSG25832.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_and_garage_LOD2-EPSG25832.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv2/Building_and_garage_LOD2-EPSG25832.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_and_garage_LOD2-EPSG25832.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD1-LocalEngineeringCRS.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD1-LocalEngineeringCRS.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD1-LocalEngineeringCRS.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD4-EPSG25832.gml -config testConfigWithStreaming.yml -xmlReport ./output/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD4-EPSG25832.xml

echo END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD4-EPSG25832.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Building/Opera-Lyon_CityGML3.0_LOD2_with_xAL3_FullyStructured.gml -config testConfigWithStreaming.yml -xmlReport ./output/Building/Opera-Lyon_CityGML3.0_LOD2_with_xAL3_FullyStructured.xml

echo END of parsing ./examples/Building/Opera-Lyon_CityGML3.0_LOD2_with_xAL3_FullyStructured.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Building/Opera-Lyon_CityGML3.0_LOD2_with_xAL3_FreeText.gml -config testConfigWithStreaming.yml -xmlReport ./output/Building/Opera-Lyon_CityGML3.0_LOD2_with_xAL3_FreeText.xml

echo END of parsing ./examples/Building/Opera-Lyon_CityGML3.0_LOD2_with_xAL3_FreeText.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Building/Building_CityGML3.0_LOD2_with_several_attributes.gml -config testConfigWithStreaming.yml -xmlReport ./output/Building/Building_CityGML3.0_LOD2_with_several_attributes.xml

echo END of parsing ./examples/Building/Building_CityGML3.0_LOD2_with_several_attributes.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Building/JeffersonBuilding_CityGML3.0_LOD1_with_xAL3_CommonTypes.gml -config testConfigWithStreaming.yml -xmlReport ./output/Building/JeffersonBuilding_CityGML3.0_LOD1_with_xAL3_CommonTypes.xml

echo END of parsing ./examples/Building/JeffersonBuilding_CityGML3.0_LOD1_with_xAL3_CommonTypes.gml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Building/BuildingUnits_Storeys_xlink.gml -config testConfigWithStreaming.yml -xmlReport ./output/Building/BuildingUnits_Storeys_xlink.xml


echo END of parsing ./examples/Building/BuildingUnits_Storeys_xlink.gml -config testConfigWithStreaming.yml

java -classpath app/*:plugin/* de.hft.stuttgart.citydoctor2.CityDoctorValidation -in ./examples/Building/FZK-Haus_CityGML3.0_LOD3_with_interior.gml -config testConfigWithStreaming.yml -xmlReport ./output/Building/FZK-Haus_CityGML3.0_LOD3_with_interior.xml

echo END of parsing ./examples/Building/FZK-Haus_CityGML3.0_LOD3_with_interior.gml
```

Reviewing the output on the [separate](./resources/20240318_outputlog.txt) page.

The following logs appear after the Exception messages, therefore the related files might be the triggers of the Exceptions.

```
END of parsing ./examples/XLink-examples/5_Building_with_Building_Installation/CityGML_2.gml

END of parsing ./examples/XLink-examples/5_Building_with_Building_Installation/CityGML_3.gml

END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv3/Building_LOD3-EPSG25832.gml

END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD3-EPSG25832.gml

END of parsing ./examples/Examples-from-CityGML-2.0/building/CityGMLv2/Building_LOD4-EPSG25832.gml

END of parsing ./examples/Building/FZK-Haus_CityGML3.0_LOD3_with_interior.gml
```

