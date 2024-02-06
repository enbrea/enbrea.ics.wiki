## Introduction

iCalendar, formally defined in [RFC 5545](https://datatracker.ietf.org/doc/html/rfc5545), is a standardized format designed for representing and exchanging calendar and scheduling information digitally. It serves as a text-based data interchange format, facilitating interoperability between different calendar applications, services, and devices.

At its core, iCalendar organizes calendar information into several components, each describing specific aspects of events, tasks, and reminders. These components include:

1. **Event Component:** Represents scheduled occurrences and includes properties such as start and end times, summary, description, location, and participants.

2. **To-Do Component:** Describes tasks or actions to be completed, including due dates, priorities, and completion status.

3. **Alarm Component:** Defines reminders or notifications associated with events or tasks, specifying methods of alert such as email, sound, or visual cues.

4. **Time Zone Component:** Specifies time zone information to ensure accurate representation of dates and times across different geographical regions.

iCalendar uses a standardized date and time format based on the Gregorian calendar system, enabling consistent interpretation across diverse platforms. It supports recurring events and exceptions, allowing for the representation of complex scheduling patterns like daily meetings or bi-weekly appointments.

Additionally, iCalendar supports the attachment of files or resources to calendar entries, enhancing the richness of scheduling data. This feature enables users to associate documents, images, or URLs with specific events or tasks, providing additional context or reference materials.

The ENBREA ICS library provides classes for parsing iCalendar sources and building iCalendar outputs.

## Reading from iCalendar sources

+ The [IcsReader](../blob/main/src/IcsReader.cs) class implements an iCalendar reader that parses a stream of iCalendar-formatted data.

## Generating iCalendar outputs

+ The [IcsWriter](../blob/main/src/IcsWriter.cs) class implements a iCalendar writer that generates iCalendar-formatted streams.	
