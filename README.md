# dev2lgb.github.io

Store-required pages for published apps. App Store Connect and Google Play
both need a publicly reachable privacy policy URL, and the App Store also
requires a support URL — this repository exists to serve them.

The application source lives in its own private repository; only these pages
are public.

## Apps

| App | Privacy | Support |
| --- | --- | --- |
| [OpenSnore](opensnore/) | [privacy.html](opensnore/privacy.html) | [support.html](opensnore/support.html) |
| [YouTube 업로드 도구](youtube/) (Google OAuth) | [privacy.html](youtube/privacy.html) | [terms.html](youtube/terms.html) |

## Updating

The pages are authored in each app's own repository (`docs/`) and copied here
to publish. Edit them there, then copy the folder across, so the app and its
policy cannot drift apart.
