## Query Specifications
Each query and its results are specified below, along with their datatypes in brackets. For how these queries and files are used, see the [O3_Input User Guide](User_Guide.md).

### PatCourseInfo

#### GetSessionInfo

| O3_Input Value | Data Type |
| -------------- | --------- |
| Patient_MRN    | string    |
| RTCourse_Name | string |
| Patient_SexAtBirth | string |
| Patient_DateOfBirth | DateTime or Date |
| Patient_DateOfDeath | DateTime or Date |
| Patient_CauseOfDeath | string |
| Patient_Race | string |
| PatientSer | int | 
| CourseSer | int | 
| SessionSer | int | 
| RTTreatedPlan_Name | string |
| RTPlanSer | int | 
| PlanSetupSer | int | 
| RTCourse_Objective | string |
| RTTreatedPlan_DicomPlan_UID | string |
| RTTreatedPlan_DicomDose_UID | string | 
| RTCourseSession_Number | int |
| RTCourseSession_DateOfRecord | DateTime or Date |
| DateFirstTreatmentOfPlan | DateTime or Date |
| DateLastTreatmentOfPlan | DateTime or Date |
| RTTreatedPlan_Modality | string |
| RTTreatedPlanDetailsXRT_Technique | string |
| RTTreatedPlanDetailsXRT_Energy | string |
| RTCourseSession_NCBCTInSession | int |
| RTCourseSession_NkVInSession | int |
| RTCourseSession_NMVInSession | int |
| PatientInformation_DateOfRecord | Datetime or Date  |
| PatientInformation_AddressOfDomicile | string |
| PatientInformation_PostalCodeDomicile | string |

#### GetDiagStagingInfo

| O3_Input Value | Data Type |
| -------------- | --------- |
| Patient_MRN | string |
| RTCourse_Name | string |
| DiagStaging_DateOfRecord | DateTime or Date |
| DiagStaging_ICDCode | string |
| DiagStaging_Overall | string |
| StageComponents | string, comma separated stage components (e.g. [T stage], [N stage], [M Stage]) |
| DiagnosisDescription | string, optional |
| DiagnosisName | string, optional |
| PatientSer | int |
| CourseSer | int |

#### GetDICOMImagesInfo

| O3_Input Value | Data Type |
| -------------- | --------- |
| Patient_MRN | string |
| RTCourse_Name | string |
| SeriesModality | string |
| SliceType | string |
| Image_DateOfRecord | DateTime or Date |
| Image_DICOMSeriesUID | string |
| Image_PatientOrientation | string |
| IsCT | int |
| IsMV | int |
| IskV | int |
| HoursFromStartOfTx | float |
| Image_BodyStructure | string, optional |
| Image_Type | string |
| PatientSer | int | 
| CourseSer | int |
| SeriesSer | int |

#### GetCourseTargets

| O3_Input Value | Data Type |
| -------------- | --------- |
| RTCourseTargetDose_VolumeName | string |
| RTCourseTargetDose_VolumeDose | int or float |
| RTCourseTargetDose_DoseUnit | string |

#### GetPhaseInfo
| O3_Input Value | Data Type |
| -------------- | --------- |
| RTPhase_DateOfRecord | DateTime or Date |
| RTPhase_Name | string | 
| RTPhase_Technique | string |
| RTPhase_Modality | string | 
| RTPhase_NumberOfFractions | int | 
| RTPhaseTarget_VolumeName | string |
| RTPhaseTarget_VolumeDose | float | 
| RTPhaseTarget_DoseUnit | string 

### SiteInfo

#### GetHCOTreatmentUnitInfo

| O3_Input Value | Data Type | O3 Variable |
| -------------- | --------- | ----------- |
| HospitalName | string | HCO_Site_Name |
| DepartmentName | string | HCO_SiteImgTrtUnitInfo_DepartmentName |
| MachineId | string | HCO_SiteImgTrtUnitInfo_Name | 
| MachineMake | string | HCO_SiteImgTrtUnitInfo_Make |
| MachineModel | string | HCO_SiteImgTrtUnitInfo_Model |
| DateInstalled | DateTime or Date | HCO_SiteImgTrtUnitInfo_DateOfInstallation |
| MachineSerialNo | string | HCO_SiteImgTrtUnitInfo_SerialNumber |
| ResourceSer | int | |

#### GetPatByUnitCount

| O3_Input Value | Data Type |
| -------------- | --------- |
| HCO_SiteCount_DateOfRecord | DateTime |
| HCO_SiteUnitUtilizationCount_NameOfUnit | string |
| NPatients | int |
| NSessions | int |

#### GetPatCourseCount

| O3_Input Value | Data Type |
| -------------- | --------- |
| HCO_SiteCount_DateOfRecord | DateTime or Date |
| NumberofPatients | int |
| NumberofRadiationTherapyTreatmentCourses | int |
| NumberofRadiationTherapyTreatmentSessions | int |
