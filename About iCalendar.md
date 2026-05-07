iCalendar, formally defined in [RFC 5545](https://datatracker.ietf.org/doc/html/rfc5545), is a standardized format designed for representing and exchanging calendar and scheduling information digitally. It serves as a text-based data interchange format, facilitating interoperability between different calendar applications, services, and devices.

At its core, iCalendar organizes calendar information into several components, each describing specific aspects of events, tasks, and reminders. These components are:

1. **Calendar Component (`VCALENDAR`):**  
   The root container of every iCalendar document. It defines general calendar metadata such as version information, product identifier, calendar scale, and scheduling method. All other iCalendar components are nested inside the `VCALENDAR` component.

2. **Event Component (`VEVENT`):**  
   Represents scheduled occurrences such as meetings, appointments, conferences, holidays, or reminders. Events include properties such as start and end times, summary, description, location, organizer, attendees, recurrence rules, and categories.

3. **To-Do Component (`VTODO`):**  
   Describes tasks or actions to be completed, including due dates, priorities, completion status, percentage complete, and recurrence information. `VTODO` components are commonly used in task management systems.

4. **Journal Component (`VJOURNAL`):**  
   Represents journal or diary entries associated with a calendar date. Unlike events, journal entries typically do not reserve time on a calendar and are mainly informational.

5. **Free/Busy Component (`VFREEBUSY`):**  
   Defines scheduling availability information. It is used to communicate time periods during which a person or resource is busy or available. This component is commonly used in meeting scheduling and calendar interoperability scenarios.

6. **Alarm Component (`VALARM`):**  
   Defines reminders or notifications associated with events or tasks, specifying methods of alert such as email, sound, or visual cues. Alarms may trigger before, during, or after the associated calendar item.

7. **Time Zone Component (`VTIMEZONE`):**  
   Specifies time zone definitions to ensure accurate representation of dates and times across different geographical regions and daylight-saving transitions. Timezone definitions may contain subcomponents such as `STANDARD` and `DAYLIGHT`.

8. **Standard Time Subcomponent (`STANDARD`):**  
   A subcomponent of `VTIMEZONE` that defines transitions into standard time, including UTC offsets and transition rules.

9. **Daylight Time Subcomponent (`DAYLIGHT`):**  
   A subcomponent of `VTIMEZONE` that defines daylight-saving time transitions and corresponding UTC offsets.

The following diagram illustrates the overall iCalendar structure.

```text
VCALENDAR
 ├── VEVENT
 │    └── VALARM
 │
 ├── VTODO
 │    └── VALARM
 │
 ├── VJOURNAL
 │
 ├── VFREEBUSY
 │
 ├── VTIMEZONE
 │    ├── STANDARD
 │    └── DAYLIGHT
 │
 └── Custom Components (X-*)
```

iCalendar uses a standardized date and time format based on the Gregorian calendar system, enabling consistent interpretation across diverse platforms. It supports recurring events and exceptions, allowing for the representation of complex scheduling patterns like daily meetings or bi-weekly appointments.

Additionally, iCalendar supports the attachment of files or resources to calendar entries, enhancing the richness of scheduling data. This feature enables users to associate documents, images, or URLs with specific events or tasks, providing additional context or reference materials.
