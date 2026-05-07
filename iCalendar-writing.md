The [IcsWriter](../blob/main/src/IcsWriter.cs) class generates a iCalendar stream or file.

As an example, let's generate the following iCalendar file:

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

The following code writes to the data to the iCalendar file:

``` csharp
// Create iCalendar file stream
using var strWriter = new StreamWriter("c:\\output.ics");

// Create iCalendar writer
var icsWriter = new IcsWriter(strWriter);

// Create calendar instance
var icsCalendar = IcsCalendar.CreateWithoutDefaults();

// Calendar properties
icsCalendar.Version = new IcsVersion("2.0");
icsCalendar.Method = new IcsMethod("PUBLISH");
icsCalendar.ProductId = new IcsProductId("-//beispiel.de//iCal//DE");

// Add event
var icsEvent = icsCalendar.AddEvent();

// Event properties
icsEvent.Uid = new IcsUid("1001@beispiel.de");
icsEvent.Created = new IcsCreated(new DateTime(2022, 5, 26, 02, 30, 30));
icsEvent.LastModified = new IcsLastModified(new DateTime(2022, 5, 26, 02, 30, 30));
icsEvent.DateTimeStamp = new IcsDateTimeStamp(new DateTime(2022, 5, 26, 02, 30, 30));
icsEvent.Summary = new IcsSummary("Winterferien 2022 Berlin");
icsEvent.Start = new IcsDateTimeStart(new DateOnly(2022, 1, 29));
icsEvent.End = new IcsDateTimeEnd(new DateOnly(2022, 2, 6));
icsEvent.Url = new IcsUrl(new Uri("http://www.beispiel.de"));
icsEvent.Transparency = new IcsTransparency(IcsTransparencyType.Transparent);
icsEvent.CategoriesList.Add(new IcsCategories(new string[] { "Holidays", "Berlin" }));

// Write everything to the file
icsWriter.Write(icsCalendar);
```

For large files or server-side applications, asynchronous processing is recommended.

``` csharp
// Create iCalendar file stream
using var strWriter = new StreamWriter("c:\\output.ics");

// Create iCalendar writer
var icsWriter = new IcsWriter(strWriter);

// Create calendar instance
var icsCalendar = IcsCalendar.CreateWithoutDefaults();

// Calendar properties
icsCalendar.Version = new IcsVersion("2.0");
icsCalendar.Method = new IcsMethod("PUBLISH");
icsCalendar.ProductId = new IcsProductId("-//beispiel.de//iCal//DE");

// Add event
var icsEvent = icsCalendar.AddEvent();

// Event properties
icsEvent.Uid = new IcsUid("1001@beispiel.de");
icsEvent.Created = new IcsCreated(new DateTime(2022, 5, 26, 02, 30, 30));
icsEvent.LastModified = new IcsLastModified(new DateTime(2022, 5, 26, 02, 30, 30));
icsEvent.DateTimeStamp = new IcsDateTimeStamp(new DateTime(2022, 5, 26, 02, 30, 30));
icsEvent.Summary = new IcsSummary("Winterferien 2022 Berlin");
icsEvent.Start = new IcsDateTimeStart(new DateOnly(2022, 1, 29));
icsEvent.End = new IcsDateTimeEnd(new DateOnly(2022, 2, 6));
icsEvent.Url = new IcsUrl(new Uri("http://www.beispiel.de"));
icsEvent.Transparency = new IcsTransparency(IcsTransparencyType.Transparent);
icsEvent.CategoriesList.Add(new IcsCategories(new string[] { "Holidays", "Berlin" }));

// Write everything to the file
await icsWriter.WriteAsync(icsCalendar);
```
