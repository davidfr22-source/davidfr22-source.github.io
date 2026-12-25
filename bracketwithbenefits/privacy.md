---
layout: default
title: Bracket with Benefits Privacy Policy
---
# Bracket with Benefits Privacy Policy

Effective December 25, 2026

{{ site.developer }} provides Bracket with Benefits. You can explore sample pools without signing in. When you create or join a live pool, the app stores your entries online so your group can play together.

## Accounts and pools

Sign in with Apple provides an account identifier and, if you share it, your name. The app uses Google Firebase Authentication to sign you in. It stores your profile, pool memberships, display name, nickname, picks, tiebreakers and submission times in Cloud Firestore. It also stores pool settings, join codes, results and trophy records. Firebase Cloud Functions handles tasks such as joining pools, tournament updates and sending reminders. Your phone caches data for faster access.

Pool members can see names, nicknames and submission status. They can see one another’s picks once the pool locks. A person managing a paper entry can see its picks before lock. Commissioners can enter names and picks for others, so ask permission before adding someone. Share your join code only with people you want in your pool.

## Reports and blocking

If you report a player, contest, paper bracket or trophy record, we store your account ID, the account ID of the person responsible for it, the reason, anything you add, and a copy of the reported text. We use this to review the report. If you block someone, we store their account ID and name with your profile until you unblock them or delete your account. If a commissioner removes you from a contest, the contest keeps your account ID so you can’t rejoin.

Deleting your account also deletes your Trophy Room. Reports may be kept after an account is deleted.

## Camera and photos

If you scan a paper bracket or select an image, the app reads it on your iPhone using Apple Vision. The scanner processes the image locally. When you save an entry in a live pool, the entry details and picks go to Firebase. The scanner does not upload the original image.

## Notifications and network requests

The app uses Firebase Cloud Messaging and Apple Push Notification service for reminders and updates. Firebase can generate an installation identifier even if you have not enabled alerts. The app stores notification preferences and delivery identifiers with your profile. You can change your preferences in Account or turn off alerts in iPhone Settings.

Starting with version 1.0 build 10, the app draws team badges on your device using school colors and abbreviations. Displaying a badge does not send a request to an external image service.

The demo uses fictional players and keeps changes in memory. Firebase may still initialize when you use the demo. For live pools, our servers request tournament schedules and scores from sports data providers. Those requests use tournament years and game dates and do not include your name, picks or account ID.

Services your device connects to may receive technical information such as your IP address. Firebase also processes diagnostic information about its software to support reliability and analytics. See [Google’s Firebase privacy information](https://firebase.google.com/support/privacy) and [Apple’s privacy policy](https://www.apple.com/legal/privacy/).

## Retention and account deletion

The app keeps account information while your account is active and pool records for standings and tournament history. Removing the app from your phone does not delete your online account.

To delete your account, open **Contests**, tap the **Account** icon, choose **Delete my account** and confirm.

* The app requests deletion of your sign-in account and profile, including saved notification settings. It removes your membership and personal entries from unlocked pools.
* In locked pools, brackets and internal identifiers remain so the standings still work. Your member name changes to “Former player” and your nickname is cleared.
* If you are the commissioner, another member takes over. If you are the only member, the pool is deleted.
* Your Trophy Room is deleted. Trophy records in other people’s Trophy Rooms may still contain names and results. Other people may also have saved copies of information you shared. Contact us about a name that remains in a trophy record.

## Contact

For privacy questions, corrections or deletion requests, email [{{ site.support_email }}](mailto:{{ site.support_email }}?subject=Bracket%20with%20Benefits%20privacy). Include only the details needed to identify the issue. Never send a password or sign-in code.

[Bracket with Benefits](../) · [Support](../support/)
