ME 2.O VERSION — Android-installable local PWA

WHAT IS INCLUDED
- Mobile-first personal discipline tracker
- Daily 11-rule checklist with DONE / NOT DONE controls
- Optional-task denominator exclusion
- Category weights and habit penalties
- Promise tracker, bad-habit counter, skills journal
- Timestamp-based study timer and session history
- Calendar, reports, rewards, JSON backup/import and CSV export
- Local browser persistence and basic offline cache

ANDROID INSTALLATION
1. Host this folder on an HTTPS static host (for example GitHub Pages, Netlify, or Vercel).
2. Open the deployed URL in Chrome on Android.
3. Open Chrome menu and choose Install app or Add to Home screen.
4. Launch ME 2.O VERSION from the home screen.

IMPORTANT LIMITATIONS
- This is a local PWA, not a signed Android APK and not a Play Store release.
- Data stays in the browser storage on this device. Clearing site data can erase it; export JSON backups regularly.
- No authentication, Supabase/Firebase sync, multi-user accounts or server backup is configured.
- The 6-month reward is not yet automated. Reward settings are not independently configurable.
- A user can submit one snapshot per tracking day; submissions are not editable after submission.
- The timer uses timestamps to catch up after returning from background, but Android may suspend background execution.
- This first build is a functional foundation and still needs full QA, accessibility review and scoring/reward edge-case validation before production use.
