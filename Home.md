[[iCalendar|About iCalendar]] is a file format used to store and exchange calendar information, such as events, appointments, and tasks, allowing for interoperability between different calendar applications and services. Files formatted according to the specification usually have an extension of `.ics`.

The ENBREA ICS library provides classes for parsing iCalendar sources and building iCalendar outputs.

## Setup

Install via NuGet:

```bash
dotnet add package Enbrea.Ics
```

Package reference:

```xml
<PackageReference Include="Enbrea.Ics" Version="x.y.z" />
```

## Reading from iCalendar sources

+ The [IcsReader](../blob/main/src/IcsReader.cs) class implements an iCalendar reader that parses a stream of iCalendar-formatted data.

## Generating iCalendar outputs

+ The [IcsWriter](../blob/main/src/IcsWriter.cs) class implements a iCalendar writer that generates iCalendar-formatted streams.	
