# Incident: 2026-12-02 09-25-54

## Summary

Between **09:25** and **09:32** on **2026-12-02**, approximately **100%** of
users experienced failed pizza orders placed through JWT Pizza. The event was
triggerd by chaos mode being initiated in the JWT Pizza Factory as part of a
scheduled test.

The event was detected by Grafana Alerts. The on-call engineer started
diagnosing the event by checking the (identical) error logs on a designated
Grafana dashboard, starting with the first error detected. Service was restored
by visiting the URL included in the erroneous response body.

No tickets, emails, calls, or other customer responses were received following
this incident. No further impact was detected.

## Detection

The event was detected by Grafana Alerts and sent to the scheduled, on-call
engineer using Grafana OnCall at **09:26:08**. The alerts, labeled **'Errors
Logged'** and **'Factory Errors'**, were rigged to go off (respectively) if any
general errors were logged by the system and specifically any factory
warnings/errors were logged. The on-call engineer acknowledged the alert _27
seconds later_ at **09:26:35**.

The pending period for the **Errors Logged** and **Factory Errors** alerts was
set to 0s, so there was no way to reduce the Grafana OnCall response time.

Due to the expected nature of the incident, the on-call engineer responded very
quickly. However, to achieve this alertness, many other false alarms had to be
reconfigured to ensure only relevant alerts paged the engineer in the scheduled
time period. A few of the other alerts were going off due to an incorrect
response to having No Data to report on. This caused a constant string of alerts
before the testing window, and had to be remedied just before the window opened.
This reconfiguration was handled by the on-call engineer, **Abigail Peterson**.

## Impact

For **6 minutes** between **09:25:54** and **09:32:57** UTC on **2026-12-02**,
**100%** of users experienced failed pizza orders placed through JWT Pizza. As
this was a test incident, no real users were affected and no real data was lost.
However, had this been a real incident **100%** of users would have been
affected when ordering from the JWT Pizza site, and their orders would have been
lost and required compensation. We recieved no customer response to the testing
behavior.

## Timeline

> [!NOTE] Detail the incident timeline. We recommend using UTC to standardize
> for timezones. Include any notable lead-up events, any starts of activity, the
> first known impact, and escalations. Note any decisions or changed made, and
> when the incident ended, along with any post-impact events of note.

All times are in UTC

2026-12-01

- _23:34_ - Chaos initiated through JWT Pizza Factory Page

2026-12-02

- _08:00_ - Chaos window opens (incident scheduled to occur between **08:00**
  and **15:00**)
- _09:25:54_ - First Error logged
- _09:26:06_ - Grafana Alert Group Registered
- _09:26:08_ - Critical OnCall notifications sent to Abigail Peterson
- _09:26:35_ - Critical Alerts acknowledged by Abigail Peterson. Diagnosing
  begins (checking error logs)
- _09:28:43_ - Resolution URL discovered in erroneous response body
- _09:30:12_ - URL opened, chaos resolved. Chaos mode no longer reported on JWT
  Pizza Factory Page.
- _09:31:04_ - First successful pizza order completed with status code 200.
  Problem is evaluated to being solved.
- _09:32:57_ - Grafana OnCall Alert resolved by Abigail Peterson with the note:
  _"Chaos monkey; resolved by opening URL"_

## Response

After recieving a page at **09:26:08**, Abigail Peterson checked the dashboard
at **09:26:35** on Grafana. Since she acknowledeged the alert and was able to
resolve the issue in a timely manner, no further alerts were issued (as they
would have if the engineer had not acknowledged the alert for more than five
minutes).

## Root cause

> [!NOTE] Note the final root cause of the incident, the thing identified that
> needs to change in order to prevent this class of incident from happening
> again.

The event was triggerd by chaos mode being initiated in the JWT Pizza Factory
Page at **23:34** on **2026-12-02** as part of a scheduled test of incident
escalation and response. This scheduled event caused all order requests to the
JWT Pizza Factory to respond with an error code and a response body of:

```json
{
    "message": "chaos monkey",
    "reportUrl": "https://pizza-factory.cs329.click/api/support/3c502bbf51654bbb809cd2526e53dd97/report/b8x1d0rv"
}
```

## Resolution

Service was restored by visiting the URL included in the endpoint response body.
Restoration was then evaluated by ensuring successful pizza orders could be
fulfilled again and checking that _"chaos mode"_ was no longer reporting as
active on the JWT Pizza Factory account page.

## Prevention

This same route cause has not resulted in any other incidents, and no more are
anticipated as long as the chaos testing is not iniciated via the factory site.

## Action items

Since this was a successful test of a prepared system, no further action is
required at this time.
