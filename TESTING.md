# Campus Event Manager — Testing Guide

## Manual checks
1. Create an event with a future date, venue, and category.
2. Try to add an event in the past and verify it is rejected.
3. Search by event name and venue.
4. Filter by category and verify the visible event cards.
5. RSVP to an event, then cancel the RSVP and verify the summary changes.
6. Use Add to calendar and confirm an .ics file downloads for the selected event.
7. Refresh the page and confirm events and RSVP choices remain available.

## Scope
This is a front-end demonstration. Event records are stored in the current browser; RSVPs are not sent to a college server.

## Verify joined-events filter

- RSVP to one event and enable **Show only events I joined**.
- Confirm only RSVP-confirmed events remain visible.
- Cancel an RSVP while the filter is active and confirm that event is hidden.
