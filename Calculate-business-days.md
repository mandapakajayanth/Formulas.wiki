First, calculate the Immediate business day, then remove it from two dates.
--------------------------------------------------------------------------------------------------------------------------
Data Type - Formula (Date)
Name  - Immediate Business Working Day

IF(
ISNULL(LastStageChangeDate),
Datevalue(CreatedDate) - CASE(MOD(Datevalue(CreatedDate) - Date(2022,11,1),7),4,1,5,2,0),
Datevalue(LastStageChangeDate) - CASE(MOD(Datevalue(LastStageChangeDate) - Date(2022,11,1),7),4,1,5,2,0)
)
--------------------------------------------------------------------------------------------------------------------------
Data Type - Formula (Number)
Name  - Stage Age

(5 * ( FLOOR((TODAY() - DATE(1900,1,8))/7)) + MIN (5, MOD(TODAY() - DATE(1900,1,8),7)))
-
(5 * ( FLOOR((Immediate_Business_Working_Day__c - DATE(1900,1,8))/7)) + MIN (5, MOD( Immediate_Business_Working_Day__c - DATE(1900,1,8),7)))