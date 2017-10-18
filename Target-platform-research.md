Per https://github.com/jeremyckahn/jambi/wiki/JambiUI:-Technology-choices#target-platform, we need to figure out what platform to initially target.  The options are:

* Standard in-browser SPA
* Electron app
* Google Chrome App

Considerations:

* Local storage capacity
* Ease of development/releases
* Vendor lock-in
* Asset serving

_To do: Fill in the blanks below_

## Standard in-browser SPA

* **Local storage capacity:** https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Browser_storage_limits_and_eviction_criteria#Storage_limits
* **Ease of development/releases:** As easy as any SPA.
* **Vendor lock-in:** None!
* **Asset serving:**: [Data URIs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs) work as a hack, but don't lend themselves to any sort of practical reuse

*The local storage and asset management constraints this platform creates make this a nonstarter*.

## Electron app

* **Local storage capacity:**
* **Ease of development/releases:**
* **Vendor lock-in:**
* **Asset serving:**

## Google Chrome App

* **Local storage capacity:**
* **Ease of development/releases:**
* **Vendor lock-in:**
* **Asset serving:**