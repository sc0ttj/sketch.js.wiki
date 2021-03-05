Here's a small collection of related guides, libraries and tools, which might play nice with `Sketch.js`:

## Guides

### Pointer events

This fairly new API can handle mouse, trackpad, touchscreen (finger and pen), etc... and it supports pressure sensitivity (pens for drawing tablets, etc).

- https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events (in JS)
- https://developer.mozilla.org/en-US/docs/Web/CSS/pointer-events (in CSS)

### Touch events

Older than Pointer Events API.. Used by browsers for touch screen smartphones, tablets etc.

- https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent
- https://developer.mozilla.org/en-US/docs/Web/API/Touch_events/Using_Touch_Events
- https://developer.mozilla.org/en-US/docs/Web/API/Touch_events/Multi-touch_interaction
- https://developer.mozilla.org/en-US/docs/Web/API/Touch_events/Supporting_both_TouchEvent_and_MouseEvent

### Handling "gestures":

- https://medium.com/@auchenberg/detecting-multi-touch-trackpad-gestures-in-javascript-a2505babb10e
- https://dev.to/danburzo/pinch-me-i-m-zooming-gestures-in-the-dom-a0e (detect "Gestures" using JS)

### Game development in JS

- https://github.com/gamedev-js/gamedev-js - stuff this guy uses, a write-up

## JS libraries 

### Touch and Pointer Event libraries

- https://github.com/pukhalski/tap - easy unified handling of user interactions such as mouse, touch and pointer events
- https://github.com/d4nyll/lethargy - distinguish between scroll events initiated by the user, and those by inertial scrolling
- https://github.com/stuyam/pressure - handle `Force Touch`, `3D Touch`, `Pointer Pressure` APIs (some trackpads)
- https://gist.github.com/oslego/7265412 - return all elems under cursor (`document.elementsFromPoint()` ponyfill)

### `window` Events

- https://github.com/Financial-Times/o-viewport - debounced window events

### Keyboard events

- https://github.com/madrobby/keymaster - easy support for keyboard shortcuts ("hotkeys")

### Animation

- https://github.com/sc0ttj/component/issues/33 - good list of fast, _spring-based_ animation libraries
- https://github.com/nextapps-de/fat - "the fastest and most lightweight animation tool" (was faster than GSAP for me 👍 )
- https://github.com/rezoner/ease - simple easings API (also see [this gist](https://gist.github.com/rezoner/713615dabedb59a15470) for just the functions) 
- https://github.com/robinweser/small-color - a tiny color conversion and manipulation library
- https://github.com/devrafalko/matrixDecoder - more accurate `.getBoundingRectClient()`, takes into account 3d transforms

### Audio

- https://github.com/sc0ttj/awesome-javascript-audio - big list of JS audio stuff
- https://github.com/rezoner/SoundOnDemand - simple game library for JS games (uses Web Audio API)
- https://github.com/veltman/loopify - seemless audio looping (even on mobile)

### Canvas stuff

Other canvas libraries:

- https://github.com/mattdesl/canvas-sketch - creative coding tool
- https://github.com/kevinroast/phoria.js - 3d canvas library
- https://github.com/drojdjou/squareroot.js - makes "creative coding" easy, webGL, "Unity-like" approach
- https://github.com/luileito/jsketch - use it for drawing/painting apps, with brushes, etc
- https://github.com/ericdrowell/concrete - enables hit detection, layer support and more (6kb)

Even simpler stuff - could be used to create nice little add-ons for Sketch.js (brush tools, etc):

- https://github.com/goessner/canvas-area - custom "controller" for canvas (pan, zoom (etc) whole canvas)
- https://github.com/franciscop/faster - simple JS API for drawing to canvas
- https://github.com/francisrstokes/microcan - another simple JS API for drawing to canvas
- https://github.com/ticking-clock/responsive-canvas - little function to make a canvas respsonsive by default
- https://gist.github.com/akilism/31380d3f097852083649 - cnvs.js.. a very lightweight canvas re-rendering thing

### SVG stuff

- https://github.com/riccardoscalco/textures - auto "textures" (creates patterns to attach to elems as styles)

### Maths stuff:

- https://www.npmjs.com/package/js-2dmath - a comprehensive library
- https://github.com/gamedev-js/vmath - maths library for games
- https://github.com/Jam3/math-as-code/ - code examples for various things
- https://github.com/likerRr/mathf-js - port of Unit3Ds maths library (incs only the functions JS doesnt have) 
- https://github.com/francisrstokes/vec-la-fp - tiny functional 2d linear algebra matrix stuff
- https://github.com/bcherny/matrix-utilities - tiny, very fast
- https://www.npmjs.com/package/matrix-reef.js - fast matrix stuff
- https://github.com/wbrickner/NanoGeoUtil.js - tiny, fast euclidean distance stuff
- https://gist.github.com/xem/99930986c5333125a13b0ea50600391f - some games maths examples/tips

### Performance

Caching of animations/functions:

- https://github.com/aduth/memize (0.3kb minified & gzipped and one of the fastest ones around)
- https://github.com/anywhichway/nano-memoize (0.8kb minified, very fast, based on others but with extra fixes)
- https://github.com/Lexxus/super-memoize (very fast, based on nano-memoize, plus performance tweaks)
- https://github.com/luwes/memo (based on fast-memoize, uses shallow obj comparison, not JSON Stringify)

Fast functions to replace native JS funcs: 

- https://github.com/codemix/fast.js - some very fast string functions, among others

### Small game libraries & engines

- https://github.com/straker/kontra - A lightweight JavaScript gaming micro-library, optimized for js13kGames
- https://github.com/mikolalysenko/game-shell - Ready to go JavaScript shell for games or other interactive demos
- https://js13kgames.github.io/resources/ - LOADS of lightweight JS game resources

