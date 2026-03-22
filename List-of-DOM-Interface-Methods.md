### Window methods and properties
| WebRacket                                      | Javascript      |  Notes       |
|------------------------------------------------|-----------------|--------------|
| js-window-window                  | window.window                |              |
| js-window-self                    | window.self                  |              |
| js-window-document                | window.document              |              |
| js-window-name                    | window.name                  |              |
| js-set-window-name!               | window.name = "Window name"  |              |
| js-window-location                | window.location              |              |
| js-set-window-location!           | window.location = "http://example.com"   |              |
| js-window-custom-elements         | window.customElements        |              |
| js-window-history                 | window.history               |              |
| js-window-locationbar             | window.locationbar           |              |
| js-window-menubar                 | window.menubar               |              |
| js-window-personalbar             | window.personalbar           |              |
| js-window-scrollbars              | window.scrollbars            |              |
| js-window-statusbar               | window.statusbar             |              |
| js-window-toolbar                 | window.toolbar               |              |
| js-window-status                  | window.status                | deprecated   |
| js-set-window-status!             | window.status = "Window status"    |  deprecated |
| js-window-closed                  | window.closed                |              |
| js-window-frames                  | window.frames                |              |
| js-window-length                  | window.length                |              |
| js-window-opener                  | window.opener                |              |
| js-set-window-opener!             | window.opener = window_that_opened_me        |
| js-window-parent                  | window.parent                |              |
| js-window-top                     | window.top                   |              |
| js-window-visual-viewport         | window.visualViewport        |              |
| js-window-navigator               | window.navigator             |              |
| js-window-origin                  | window.origin                |              |
| js-window-crypto                  | window.crypto                |              |
| js-window-device-pixel-ratio      | window.devicePixelRatio      |              |
| js-window-event                   | window.event                 |  deprecated  |
| js-window-frame-element           | window.frameElement          |              |
| js-window-inner-height            | window.innerWeight           |              |
| js-window-inner-width             | window.innerWidth            |              |
| js-window-outer-height            | window.outerHeight           |              |
| js-window-outer-width             | window.outerWidth            |              |
| js-window-screen-x                | window.screenX               |              |
| js-window-screen-y                | window.screenY               |              |
| js-window-screen-left             | window.screenLeft            |              |
| js-window-screen-top              | window.screenTop             |              |
| js-window-page-x-offset           | window.pageXOffset           |              |
| js-window-page-y-offset           | window.pageYOffset           |              |
| js-window-scroll-x                | window.scrollX               |              |
| js-window-scroll-y                | window.scrollY               |              |
| js-window-screen                  | window.screen                |              |
| js-window-local-storage           | window.localStorage          |              |
| js-window-session-storage         | window.sessionStorage        |              |
| js-window-performance             | window.performance           |              |
| js-window-indexed-db              | window.indexedDB             |              |
| js-window-is-secure-context       | window.isSecureContext       |              |
| js-window-cross-origin-isolated   | window.crossOriginIsolated   |              |
| js-window-caches                  | window.caches                |              |
| js-window-speech-synthesis        | window.speechSynthesis       |              |
| js-window-style-media             | window.styleMedia            |              |
| js-window-alert                   | window.alert                 |              |
| js-window-atob                    | window.atob                  |              |
| js-window-btoa                    | window.btoa                  |              |
| js-window-blur                    | window.blur                  | deprecated   |
| js-window-cancel-animation-frame  | window.cancelAnimationFrame  |              |
| js-window-cancel-idle-callback    | window.cancelIdleCallback    |              |
| js-window-clear-interval          | window.clearInterval         |              |
| js-window-clear-timeout           | window.clearTimeout          |              |
| js-window-close                   | window.close                 |              |
| js-window-confirm                 | window.confirm               |              |
| js-window-create-image-bitmap     | window.createImageBitmap     |              |
| js-window-fetch                   | window.fetch                 |              |
| js-window-focus                   | window.focus                 |              |
| js-window-get-computed-style      | window.getComputedStyle      |              |
| js-window-get-selection           | window.getSelection          |              |
| js-window-match-media             | window.matchMedia            |              |
| js-window-move-by                 | window.moveBy                |              |
| js-window-move-to                 | window.moveTo                |              |
| js-window-open                    | window.open                  |              |
| js-window-post-message            | window.postMessage           |              |
| js-window-print                   | window.print                 |              |
| js-window-prompt                  | window.prompt                |              |
| js-window-request-animation-frame | window.requestAnimationFrame |              |
| js-window-request-idle-callback   | window.requestIdleCallback   |              |
| js-window-resize-by               | window.resizeBy              |              |
| js-window-resize-to               | window.resizeTo              |              |
| js-window-scroll                  | window.scroll                |              |
| js-window-scroll-by               | window.scrollBy              |              |
| js-window-scroll-to               | window.scrollTo              |              |
| js-window-set-interval            | window.setInterval           |              |
| js-window-set-timeout             | window.setTimeout(code)      |              |
| js-window-set-timeout/delay       | window.setTimeout(code, delay) |              |
| js-window-stop                    | window.stop                  |              |
| js-window-structured-clone        | window.structuredClone       |              |
| js-window-queue-microtask         | window.queueMicrotask        |              |
| js-window-report-error            | window.reportError           |              |


### Event
| WebRacket                                      | Javascript                     |
|------------------------------------------------|------------------------------------------|
| js-event-new                                   | new Event()                              |

### Element methods
| WebRacket                                      | Javascript                     |
|------------------------------------------------|------------------------------------------|
| js-animate                                     | animate()                                |
| js-toggle-attribute!                           | toggleAttribute()                        |
| js-after!                                      | after()                                  |
| js-append!                                     | append()                                 |
| js-before!                                     | before()                                 |
| js-prepend!                                    | prepend()                                |
| js-replace-children!                           | replaceChildren()                        |
| js-replace-with!                               | replaceWith()                            |
| js-scroll!                                     | scroll()                                 |
| js-scroll-by!                                  | scrollBy()                               |
| js-scroll-to!                                  | scrollTo()                               |
| js-scroll-into-view!                           | scrollIntoView()                         |

### CanvasRenderingContext2D methods
| WebRacket                                      | Javascript                     |
|------------------------------------------------|------------------------------------------|
| js-canvas2d-clip                               | clip()                                   |
| js-canvas2d-fill                               | fill()                                   |
| js-canvas2d-fill-text                          | fillText()                               |
| js-canvas2d-get-image-data                     | getImageData()                           |
| js-canvas2d-is-point-in-path                   | isPointInPath()                          |
| js-canvas2d-is-point-in-stroke                 | isPointInStroke()                        |
| js-canvas2d-put-image-data                     | putImageData()                           |
| js-canvas2d-round-rect                         | roundRect()                              |
