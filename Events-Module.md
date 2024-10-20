## Purpose

IEEE NITK conducts several events (workshops, talks, competitions, etc.) throughout the year. Most of these events have registrations on the website itself and follow a very similar template. Keeping track of event schedules, POCs, volunteers and requests to the media/website teams becomes tedious. Once the event concludes, up to 3 reports have to be made for the event (IIC, Institute and IEEE vTools). Additionally, quarterly/half-yearly/yearly reports have to be compiled with the details of each event. The Events Module will serve as the single source of truth for all event related information and ease the process of preparing reports for any and all use cases.

## Features

- Anyone can register for an event
- Webmasters can create template-based event landing pages
- Core members can send event-related emails to participants
- Members can schedule events on the annual calendar.
- Members can assign POCs for each event.
- Members can raise requests to the website and media teams for outreach content.
- Core members can upload promotional content to LinkedIn, Instagram and Telegram channels.
- Members can upload the report of the event on the website itself.
- Core members can generate the report in different report template formats (IIC, DSW Report, vTools report).
- Core members can generate compiled reports of events based on various criteria.

## Pages

- [Template] Event Landing Page
- Events Calendar/Dashboard page
- Event Creation page
- Individual Event Management page
- Report Generation page

## Models

- Event
  - title
  - description
  - start_time
  - end_time
  - registration_url
  - meeting_url
  - instagram_url
  - linkedin_url
  - location
  - category
  - society
  - visibility
  - poc (exec_member)
  - created_at

- Volunteer
  - event
  - exec_member

- Budget
  - event
  - item
  - description
  - cost
  - source

- Report
  - event
  - objective
  - description
  - resources
  - student_turnout
  - faculty_turnout 
  - photo_1
  - photo_2
  - iic_report_url
  - dsw_report_url
  - created_at

## Who can access?

- All users can view the Events Calendar
- All Executive Members can view the Events Dashboard and Event Creation page
- All Core Members can view the Report Generation pages

## References

- Guidelines to be taken from the [Event Management Template](https://docs.google.com/document/d/1PCK4JjAQzAcrA8GZ-HElt395w1kyh9Dmja8QoJLB6dc/edit?usp=sharing).
- [Instagram Media Publish API](https://developers.facebook.com/docs/instagram-api/reference/ig-user/media)
- [Unofficial Instagram Python Client - instagrapi](https://adw0rd.github.io/instagrapi/)
- [LinkedIn Posts API](https://learn.microsoft.com/en-us/linkedin/marketing/integrations/community-management/shares/posts-api)
- [Telegram Send Message API](https://core.telegram.org/method/messages.sendMessage)