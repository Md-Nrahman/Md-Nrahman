# Md Naimur Rahman

Frontend developer (React) from Dhaka, Bangladesh. I fix bugs in open source JavaScript and Java libraries.

### Merged fixes

- **Chart.js**: every bar gets its rounded corners back when a stacked bar chart is switched to unstacked ([#12739](https://github.com/chartjs/Chart.js/pull/12739))
- **MapLibre React Native**: on Android, the compass no longer keeps running in the background when the map tracks your location ([#1779](https://github.com/maplibre/maplibre-react-native/pull/1779))
- **htmlparser2**: an open `<p>` is closed when the next table cell or row starts ([#2628](https://github.com/fb55/htmlparser2/pull/2628))
- **ta4j**: the Intraday Intensity Index multiplies by volume instead of dividing by it ([#1866](https://github.com/ta4j/ta4j/pull/1866))
- **react-hook-form**: nested field arrays no longer bring back old values after `setValue` ([#14215](https://github.com/react-hook-form/react-hook-form/pull/14215))
- **react-i18next**: `Trans` shows the right text when one tag name ends with another ([#1959](https://github.com/i18next/react-i18next/pull/1959), released in v18.0.5)
- **music-metadata**: correct sample rate for ALAC and FLAC above 65535 Hz ([#3159](https://github.com/Borewit/music-metadata/pull/3159))
- **music-metadata**: files can be overwritten on Windows with the affected Node.js versions ([#3160](https://github.com/Borewit/music-metadata/pull/3160))
- **jimp**: boxes with an `aspectRatio` keep their shape when space is tight ([#1614](https://github.com/jimp-dev/jimp/pull/1614))
- **jimp**: children that don't fit are no longer cut off at the start with `space-around` and `space-evenly` ([#1612](https://github.com/jimp-dev/jimp/pull/1612))
- **css-color**: relative colors with a missing component (`none`) and their hex output are now correct ([#189](https://github.com/asamuzaK/cssColor/pull/189))
- **dom-selector**: `:has()` finds every element when several share the same ID ([#405](https://github.com/asamuzaK/domSelector/pull/405))
- **meriyah**: an `async()` call in a default value is no longer read as a list of parameters ([#871](https://github.com/meriyah/meriyah/pull/871))
- **meriyah**: a repeated `__proto__` key is accepted in the pattern of a `for` loop ([#876](https://github.com/meriyah/meriyah/pull/876))
- **node-ical**: recurring events without a time zone use the time zone of the computer ([#636](https://github.com/jens-maus/node-ical/pull/636))
- **trading-signals**: the ZigZag indicator measures a price change against the last high or low, as its definition says ([#1605](https://github.com/bennycode/trading-signals/pull/1605))

### In review

[Chart.js](https://github.com/chartjs/Chart.js/pull/12740), [Recharts](https://github.com/recharts/recharts/pull/8743), [TanStack Table](https://github.com/TanStack/table/pull/6736), [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js/pull/9467), [ccxt](https://github.com/ccxt/ccxt/pull/31750), [XChange](https://github.com/knowm/XChange/pull/5474) and [more](https://github.com/pulls?q=is%3Apr+author%3AMd-Nrahman+is%3Aopen)

### My packages

**[photo-ready](https://github.com/Md-Nrahman/photo-ready)**: for websites where people upload photos from their phone. It takes any photo and gives you a small, upright file that is ready to upload. [Try the demo](https://md-nrahman.github.io/photo-ready/demo/).

- Opens iPhone photos (HEIC), also in browsers that can't
- Removes the location and camera details
- Keeps the file below the size you choose
- Tested in Chrome, Firefox and WebKit, the engine of Safari

**[img-to-blob-with-view](https://github.com/Md-Nrahman/img-to-blob-with-view)**: for websites where people upload images, such as a profile photo or product picture. It takes an image that was picked, dropped or pasted, gives you a `Blob` that is ready to upload, and shows a preview.

- Checks the real content, so a text file renamed to `photo.png` or a damaged image is refused
- Can limit the image type and file size, with a clear error code for each problem
- Frees the memory of old previews
- No dependencies, works with React or plain JavaScript, TypeScript types included

**[why-deprecated](https://github.com/Md-Nrahman/why-deprecated)**: for anyone who sees `npm warn deprecated` and doesn't know where it comes from. Run `npx why-deprecated` in a project to see which of your dependencies brings in each deprecated package, and which upgrade really removes it. Works with npm, pnpm and Yarn.

**[tzproof](https://github.com/Md-Nrahman/tzproof)**: for developers whose tests pass on their computer but fail somewhere else or on another day. Put `npx tzproof` in front of your test command to run your tests in other time zones and on dates such as February 29 or the day the clocks change. Works with Jest, Vitest, Mocha and Node's test runner.
