The [IcsReader](../blob/main/src/IcsReader.cs) class parses a given iCalender stream or file.

As an example, let's parse the following iCalender file and write the events back to the console output.

``` text
BEGIN:VCALENDAR
VERSION:2.0
METHOD:PUBLISH
PRODID:-//beispiel.de//iCal//DE
BEGIN:VEVENT
CREATED:20220526T023030Z
LAST-MODIFIED:20220526T023030Z
DTSTAMP:20220526T023030Z
SUMMARY:Winterferien 2022 Berlin
CATEGORIES:Holidays,Berlin
DTSTART;VALUE=DATE:20220129
DTEND;VALUE=DATE:20220206
URL:http://www.beispiel.de
TRANSP:TRANSPARENT
UID:1001@beispiel.de
END:VEVENT
END:VCALENDAR
```

The following code outputs all events:

``` csharp
// Open iCalendar file
using var strReader = new StreamReader("c:\\input.ics");

// Create iCalendar reader
var icsReader = new IcsReader(strReader);

// Parse all calendars
foreach (var icsCalendar in icsReader.Read())
{
	// Iterate through all events
	foreach (var icsEvent in icsCalendar.EventList)
	{
		Console.WriteLine($"UID: {icsEvent.Uid.Value}");
		Console.WriteLine($"SUMMARY: {icsEvent.Summary.Value}");
		Console.WriteLine($"DTSTART: {icsEvent.Start.ValueAsDateTime}");
		Console.WriteLine($"DTEND: {icsEvent.End.ValueAsDateTime}");
	}
}
```

For large files or server-side applications, asynchronous processing is recommended.

```csharp
// Open iCalendar file
using var strReader = new StreamReader("c:\\input.ics");

// Create iCalendar reader
var icsReader = new IcsReader(strReader);

// Parse all calendars
await foreach (var icsCalendar in icsReader.ReadAsync())
{
	// Iterate through all events
    foreach (var icsEvent in icsCalendar.EventList)
    {
		Console.WriteLine($"UID: {icsEvent.Uid.Value}");
		Console.WriteLine($"SUMMARY: {icsEvent.Summary.Value}");
		Console.WriteLine($"DTSTART: {icsEvent.Start.ValueAsDateTime}");
		Console.WriteLine($"DTEND: {icsEvent.End.ValueAsDateTime}");
    }
}
```

Not all iCalendar properties are mandatory. Always use `null` checks when accessing optional fields.

Example:

```csharp
if (icsEvent.Location != null)
{
    Console.WriteLine(icsEvent.Location.Value);
}
```

or:

```csharp
Console.WriteLine(icsEvent.Location?.Value);
```
