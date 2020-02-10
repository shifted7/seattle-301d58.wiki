# Reading 01: SMACSS and Responsive Web Design
## Shay Howe's intro to RWD
* Huge growth in mobile devices
  - How to build websites so they work with desktop and mobile devices?
    - Practice of RWD - Responsive Web Design
* Responsive Overview
  - Now matter the size of your screen, website looks good.
  - Ethan Marcotte - _Responsive Web Design_
  - Responsive vs Adaptive vs Mobile:
    - Responsive is fluid, Adaptive is built to switch discretely between presets
    - Mobile is a separate domain, not preferred:
      - New code base, browser sniffing
* Flexible Layouts
  - Relative Viewport Lengths - vw, vh, vmin, vmax
  - Does not advocate fixed units. Use percents instead
  - Use result = target / context and preserve as %
* Media Queries
  - @media
  - Can use logical operators and, not, only
  - Can use the min and max prefixes
  - Can use portrait or landscape orientations
  - Can use aspect-ratio and device-aspect-ratio
  - Can use pixel-ratio and device-pixel-ratio
  - Can use resolution
* Mobile First
  - Idea being that it's better for a mobile device to not have to load desktop styles
* Viewport
  - Viewport scale, resolution
* Flexible Media
  - max-width 100%
    - Doesn't work for iframes, but there is workaround

## All About Floats
* Floated elements remain a part of the flow of the web page
* Better than absolute
* Can design whole pages with floats
* clear() to clear sides of elements
* Watch for collapsing parents
* Floats get flak for being fragile
* IE has lots of bugs