# Import roadmap

- [x] Confirm permission and inspect the GitHub source.
- [x] Import application pages, catalogs, styles and assets while retaining the target runtime.
- [x] Verify representative library, class navigation, search, radio and FreshFlix browsing on desktop and phone.
- [x] Verify public endpoint safeguards and 93 existing behavioral tests (one source test skipped).
- [ ] Verify TMDB metadata (blocked: secure key entry was declined).
- [ ] Verify every remote stream and sustained television playback (blocked by external stream availability during checks).
- [ ] Publish/cut over the public address (requires the user’s publication choice).

# Document sorting
- [x] Add Newest/Oldest ordering with latest integrated additions first and Newest as default.
- [x] Preserve clean labels and sorting across listings, search, and document return navigation.
- [x] Run ordering tests and verify the sort menu in the running app.

# Homepage shelf layout
- [x] Balance wider-screen shelves into six, six, and five classes; retain four per shelf on phones.
- [x] Verify balanced rows, equal cover sizes, all classes above bottom navigation, and Baby Class navigation across eight phone, intermediate, tablet and laptop sizes.

# Shared wooden navigation
- [ ] Keep the library menu closed on arrival and open it only on request.
- [ ] Share wooden top-bar presentation across Library, Fresh Radio and Fresh TV without changing their search or theme behavior.
- [ ] Test menu interactions and verify section-specific searches and themes on desktop and phone.

# Movie playback experience
- [x] Start available movies automatically, with a muted fallback when browsers block sound.
- [x] Expose movie speed, quality and Picture-in-Picture controls on compact and wide players.
- [x] Run playback regressions and verify movie playback, speed selection and fullscreen controls in the preview; native Picture-in-Picture state is not confirmed by headless Chromium.

# Category rows and YouTube thumbnails
- [x] Add visible, end-aware category row arrows in Fresh TV and Fresh Radio while retaining touch scrolling.
- [x] Use widescreen YouTube thumbnails that fill educational video cards and previews.
- [x] Run 25 relevant tests and verify forward/backward browsing and loaded widescreen thumbnails at 390px, 695px and 1280px.
