Welcome to the STFC-EventLogger wiki!

soon...


# The Config file
## DisplayName
It's just the name that will be shown in the Scanner configuration Drop Down List for this config file
![image](https://user-images.githubusercontent.com/116633966/212661119-2067f424-cc17-460f-8d5b-008cd07971bc.png)

## MaxParallelTasks
Amount of used logical processors for OCR. Should be equal or less than your logical processors on your CPU.

## UseInvertedImages
Determines if all images should be inverted additionally before they are scanned. Gives slightly better results.

## AllianceListAnalyzerRect

## AllianceListBP

## EventListAnalyzerRect

## EventListBP

## RectSsTypeAnalyzer

## AccuracyLevelBrushLimits

## AccuracyScoreBrushLimits

## AccuracyPowerBrushLimits

## UseCopiedDataHeader
Determines whether a [header](https://github.com/Ibex666/STFC-EventLogger/wiki#copieddataheader) should be output when copying data.

## CopiedDataHeader
Header output when copying data and [UseCopiedDataHeader](https://github.com/Ibex666/STFC-EventLogger/wiki#usecopieddataheader) is _**true**_

example config ("**\t** = Tab" default column separator used for Excel)

![image](https://user-images.githubusercontent.com/116633966/212674149-062cf850-520a-475f-b8f2-3c3ed5bfced7.png)

result

![image](https://user-images.githubusercontent.com/116633966/212674248-a57e07d9-c8eb-4101-9f7a-7b62ef42f00b.png)

## CopiedDataFormat
Format for the copied data.

Field names must be between <>

Possible field names:
* Name
* Level
* Power
* Score
* PowerRanking
* EventRanking

### Example 1

config

![image](https://user-images.githubusercontent.com/116633966/212675214-0677d038-24fc-4883-a96a-5850aa97ba3d.png)

result

![image](https://user-images.githubusercontent.com/116633966/212675595-895e0d29-2e5d-4a23-8ec8-84e4ae0a3cdc.png)

### Example 2

config

![image](https://user-images.githubusercontent.com/116633966/212676510-7092b2b4-42af-4249-97b9-b93c4d13157d.png)

result

![image](https://user-images.githubusercontent.com/116633966/212676687-f6948680-7922-4cef-8849-2c3f5dd74577.png)
