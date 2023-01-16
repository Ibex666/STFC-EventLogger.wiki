Welcome to the STFC-EventLogger wiki!

# Config file
## DisplayName
```YAML
DisplayName: "Multi Task"
```
It's just the name that will be shown in the Scanner configuration Drop Down List for this config file
![image](https://user-images.githubusercontent.com/116633966/212661119-2067f424-cc17-460f-8d5b-008cd07971bc.png)

## MaxParallelTasks
```YAML
MaxParallelTasks: 8
```
Amount of used logical processors for OCR. Should be equal or less than your logical processors on your CPU.

## UseInvertedImages
```YAML
UseInvertedImages: true
```
Determines if all images should be inverted additionally before they are scanned. Gives slightly better results when set to _**true**_.

Possible values:
* true
* false

## AllianceListAnalyzerRect
```YAML
AllianceListAnalyzerRect: "3535, 200, 3735, 2015"
```

## AllianceListBP
```YAML
AllianceListBP: "245, 625, 3535, 3800"
```

## EventListAnalyzerRect
```YAML
EventListAnalyzerRect: "3600, 225, 3800, 2015"
```

## EventListBP
```YAML
EventListBP: "420, 1000, 3450, 3830"
```

## RectSsTypeAnalyzer
```YAML
RectSsTypeAnalyzer: "160, 20, 430, 80"
```

## AccuracyPowerBrushLimits
```YAML
AccuracyPowerBrushLimits:
- "0, 0.333, #ffd44545"
- "0.334, 0.5, #ffff7545"
- "0.501, 0.8, #fffff156"
```
Determines the background color in the column 'Power Accuracy' depending on the accuracy.

Any number of from/to areas can be defined, each of which has a different color.

Format of area definition:

format: `"0, 0.333, #ffd44545"`

means: `"from 0%, to 33.3%, Red"`

result

![image](https://user-images.githubusercontent.com/116633966/212685617-e1ef4030-ca81-4139-b485-ed0415b813c6.png)


## AccuracyScoreBrushLimits
```YAML
AccuracyScoreBrushLimits:
- "0, 0.333, #ffd44545"
- "0.334, 0.5, #ffff7545"
- "0.501, 0.8, #fffff156"
```
Determines the background color in the column 'Score Accuracy' depending on the accuracy.

[same as AccuracyPowerBrushLimits](https://github.com/Ibex666/STFC-EventLogger/wiki#accuracypowerbrushlimits)


## AccuracyLevelBrushLimits
```YAML
AccuracyLevelBrushLimits:
- "0, 0.1, #ffd44545"
- "0.101, 0.25, #ffff7545"
- "0.251, 0.5, #fffff156"
```
Determines the background color in the column 'Level' depending on the accuracy.

[same as AccuracyPowerBrushLimits](https://github.com/Ibex666/STFC-EventLogger/wiki#accuracypowerbrushlimits)

## UseCopiedDataHeader
```YAML
UseCopiedDataHeader: true
```
Determines whether a [header](https://github.com/Ibex666/STFC-EventLogger/wiki#copieddataheader) should be output when copying data.

Possible values:
* true
* false

## CopiedDataHeader
Header output when copying data and [UseCopiedDataHeader](https://github.com/Ibex666/STFC-EventLogger/wiki#usecopieddataheader) is _**true**_

### Example 1

config ("**\t** = Tab" default column separator used for Excel)

```YAML
CopiedDataHeader: "Name\tLevel\tPower\tScore\tPowerRanking\tEventRanking"
```

result

![image](https://user-images.githubusercontent.com/116633966/212674248-a57e07d9-c8eb-4101-9f7a-7b62ef42f00b.png)

## CopiedDataFormat
Format sequence for the copied data.

Sequence can be adjusted as desired and each field can be specified as many times as desired.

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

```YAML
CopiedDataFormat: "<Name>\t<Level>\t<Power>\t<Score>\t<PowerRanking>\t<EventRanking>"
```

result

![image](https://user-images.githubusercontent.com/116633966/212675595-895e0d29-2e5d-4a23-8ec8-84e4ae0a3cdc.png)

### Example 2

config

```YAML
CopiedDataFormat: "<EventRanking>\t<Name>\t<Level>\t<Score>\t\t\t<PowerRanking>\t<Name>\t<Level>\t<Power>"
```

result

![image](https://user-images.githubusercontent.com/116633966/212676687-f6948680-7922-4cef-8849-2c3f5dd74577.png)
