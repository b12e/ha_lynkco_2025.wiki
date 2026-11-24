Here's my lousy attempt at FAQ pages.

---

## How can I update to a new version
Home Assistant should prompt you to update when a new version becomes available. This isn't "live", there will be some delay until this happens. You can also force-update via HACS -> Lynk & Co -> Update information / Redownload version

## My integration stopped working
This can have a lot of causes, but 99% of the time, it'll be due to an expired token that Home Assistant wasn't able to renew. This can have several causes (e.g. logging in to the actual mobile app or Lynk&Co revoking all tokens). The mobile app would prompt you to log in again, but Home Assistant obviously isn't the Lynk&Co mobile app.

To confirm this is the case, check the Home Assistant logs in Settings -> System -> Logs and search for any Lynk&Co related logs containing either the message `401, message='Unauthorized'` or `Token refresh failed: 400`. If you see these, it means your access tokens are no longer valid.

Since version 2026.11.0 the integration detects this itself: Home Assistant shows an entry under Settings -> Repairs ("Authentication expired for Lynk & Co") and a notification. Click it, go through the same browser login as during setup, and your car, its entities and automations stay as they were; only the tokens are replaced.

On older versions you need to remove your car from Home Assistant and go through the login flow again by adding it again. You can do so by going to Settings -> Devices & services -> Lynk&Co -> 3 dots -> Delete, and then you can re-add Lynk&Co again as integration from the same page by going through the login flow again.

If there are other logs related to the Lynk&Co integration and you don't see a 401 Unauthorized error, please create an issue in this Github repo.

## My car's location isn't being updated
Since LynkOS 1.4.0 it is possible you need to approve a 'location sharing' permission in the privacy settings of your vehicle in order for the car to send its location to Lynk&Co. These settings can be found under [Settings -> Privacy](https://car-guide.lynkco.biz/#/car-guide-evo/E335_2027_MORE/en/1ddf3527-80fc-4c71-b3cc-058bd9060a55?fromSearch=true) on your car's infotainment screen. LynkOS 1.4.0 also reduces the amount of times the car sends its location to Lynk&Co servers: it will only report its location when you arrive at your destination.

Since version 2026.12.0 the integration checks this for you: when the car reports that automatic location sharing is turned off, an entry appears under Settings -> Repairs ("automatic location sharing is turned off"). You can ignore that entry if you keep sharing off on purpose. It is not shown for cars that report a LynkOS version older than 1.4, since the setting does not exist there.

Not sure which LynkOS version your car runs? From 2026.12.0 it is shown as Firmware on the car's device page (Settings -> Devices & services -> Lynk & Co -> your car), and in the "Software version" diagnostic sensor, which is disabled by default.

There is an undocumented and unused API to force the car to update its location which has been implemented as an action in version 0.6.1 of this integration: use the "Update location" button on the device page or the `lynkco.request_location` action.

## The action lynkco.stop_ventilate no longer exists
Version 2026.12.0 replaces `lynkco.stop_ventilate` with `lynkco.close_windows`. The Lynk & Co app dropped the command behind the old action and closes all windows instead, and the integration follows it. Change `lynkco.stop_ventilate` to `lynkco.close_windows` in your automations, scripts and dashboards; nothing else about the call changes.

Keep in mind that `lynkco.close_windows` closes every window, not only the ones that were opened for ventilation.
