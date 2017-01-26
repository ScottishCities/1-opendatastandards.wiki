## Current Case

* Event calendars and information is a major feature of the websites of local authority, often featuring on the front page, and often including a calendar widget and search function. There is usually no way for the public to export this data outside of manual data entry. 

* Similar story for opening times of Council facilities and facilities (and facilities of Arm's Length Organisations for gyms, swimming pools, museums etc) No method of obtaining these in a machine-readable format outside of manual data entry.

* [Perth and Kinross Council's events page](http://www.pkc.gov.uk/events) on the website is a fairly representative example of the situation at most local authorities.

<img src="https://raw.githubusercontent.com/ScottishCities/1-opendatastandards/master/media/pkc-events.png" alt="PKC Events" width="525" height="400">

The system behind the [Events Page](http://www.aberdeencity.gov.uk/xev_Event.asp) on Aberdeen City Council website was build on a data model which allowed sharing of events between systems / organisations.

The [Household Waste Collection Calendar](http://www.aberdeencity.gov.uk/Services/WasteCollection/FindCalendar.aspx) on Aberdeen City Council's website allows citizens to enter a postcode and house number and generate a personalised waste collection calendar which can them be downloaded as an [iCal ICS calendar file](https://en.wikipedia.org/wiki/ICalendar). 

## Issues

* While the calendar in its current form fulfils its essential function of viewing upcoming events, this format limits the reuse of data; there is no way to integrate into calendars, or into websites and applications outside of manual methods.


## Why?

* By improving and making this data available in a machine-readable format, the potential utility of the events calendar is massively increased.

* Increased opportunity for individuals, groups and organisations to use this data to plan ahead, for example, care homes could integrate leisure facility class and event timetable into their own to better plan activities.

* Events timetable, in importable format (outlook?), could enable shops to plan for perceived increases in footfall due to events occurring within area, potentially boosting commerce during these periods.

* Export options (ical, RSS among others) would allow anyone, regardless of technical ability, to benefit from the options available.


## How?

* Current method of recording events data would need to change. Master events list would need to be updated continually, this would be released under an open licence, with the site’s calendar being based off of it – this means the same data is being used by the Council’s events page and by the public under an open licence - “one single source of truth”.

* Issues with data provided externally would need to change; perhaps through a centralised system of “reporting” events on a calendar.

* A wiki-esque “anyone can edit” approach might not be completely desirable, but perhaps allowing for the events team to approve community additions to the calendar might be a suitable alternative – this could be done through a standardised form, in order to ensure that information is added in a consistent manner.

* There needs to be standard definitions in place for the fields of these events files, and guidance in place for using them. This not only includes fields like event name, description, but also standardising how the date field is applied, or needing to take into account time zones.


## Potential Issues

* Methods of data collection for adding events varies across local authorities. In Perth and Kinross, level of detail and information provided can vary considerably from entry to entry. Because of this, changes to how events are submitted and recorded will need to be considered along with any solution like this to ensure that the data is of a consistent quality.

## Example

* Open Tech Calendar, a repository of tech events throughout Britain, with focus on Scotland. Users can add events, fill out a variety of fields, and map out events. Built on open source software, ([OpenACalendar](http://ican.openacalendar.org/))

* OpenACalendar: exports as ical, RSS, ATOM, Google Calendar, CSV, among other formats, allowing for a substantial number of opportunities for reuse, regardless of the user's technical ability and preferred platform.

* Google Calendar also allows for the export of full calendars, as well as the generation of ics/ical files, although does not allow for the range of file formats offered by, for example, the Open Tech Calendar.

* Microsoft Outlook can generate calendars in the CSV format.

* Aberdeen CC is carrying out work on a bin calendar, allowing for a customer’s bin collection schedule to be exported as an ical file. This would allow, for example, reminders to be set on the customer's PC, tablet or phone.
