Per https://github.com/jeremyckahn/jambi/wiki/JambiUI:-Technology-choices#target-platform, we need to figure out what platform to initially target.  The options are:

* Standard in-browser SPA
* Electron app
* Google Chrome App

Considerations:

* Local storage capacity
* Ease of development/releases
* Vendor lock-in
* Asset serving

## Standard in-browser SPA

* **Local storage capacity:** ⛔️ [Problematic](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Browser_storage_limits_and_eviction_criteria#Storage_limits).
* **Ease of development/releases:** ✅ As easy as any SPA.
* **Vendor lock-in:** ✅ None!
* **Asset serving:** ⛔️ [Data URIs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs) work as a hack, but don't lend themselves to any sort of practical reuse

### Other thoughts

The storage capacity issues could be mitigated with third party services such as Dropbox or Google Drive, but that approach creates issues around vendor lock-in, user account management, and increased testing/development complexity.

### Verdict:

The local storage and asset management constraints this platform creates make this a nonstarter for the first milestone.  However, as the server component is developed and matured, this will likely become the ideal target platform due to its accessibility.  This isn't the end of Jambi as a standard web app!

## Electron app

* **Local storage capacity:** ✅ Limited only by the user's hard disk space.
* **Ease of development/releases:** ⚠️ It's a little more work to deal with native app shells in general (large amounts of boilerplate development assets, necessary automation), but nothing that can't be managed with enough scripting.  It looks like [Electron provides a robust system](https://electron.atom.io/docs/api/auto-updater/) for managing auto-updates.
* **Vendor lock-in:** ⚠️ This option makes Jambi dependent on Electron's interfaces, as well as inevitable quirks of supporting target environments (Mac/Windows/Linux).  It make sense to only support one OS in the short term.
* **Asset serving:** ✅ Electron can run Node modules, which gives us a great many options for local asset serving.

## ~Google Chrome App~

[lol nevermind it's a dead platform](https://blog.chromium.org/2016/08/from-chrome-apps-to-web.html)

## Atom plugin (à la [Nuclide](https://nuclide.io/))

* **Local storage capacity:** ✅ Same as Electron.
* **Ease of development/releases:** ✅ This saves literally decades of development — Jambi would get to build upon the entirety of the Atom ecosystem.  **This is the clincher.**
* **Vendor lock-in:** ⛔️ This option effectively locks us in to a native app solution forever.  This does go against the dream of having a full game development solution in the browser, but the tradeoffs are justified.
* **Asset serving:** ✅ Same as Electron.

### Verdict

Jambi will be implemented as an Atom plugin-based IDE! 🙌