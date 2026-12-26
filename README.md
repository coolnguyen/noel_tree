# Noel Tree

Open `index.html` in Chrome, Edge or a WebGL-enabled preview. Drag or swipe to turn the tree. Press **R** or click the replay button to restart the animation.

Use **Play** in the lower left to start Jingle Bells, or choose a carol to start it immediately. Each instrumental arrangement loops. Pause and resume without losing your place. Replaying the animation leaves the music playing.

## Music

The arrangements use melodies from these public-domain editions.

- [Jingle Bells](https://hymnary.org/hymn/SoS1918/139) by James Pierpont, *Songs of Service* (1918), no. 139, arranged by Henry S. Sawyer. This version starts with the refrain.
- [Silent Night](https://hymnary.org/hymn/HoLC1910/122) by Franz Gruber, *Hymns of the Living Church* (1910), no. 122.
- [Deck the Halls](https://commons.wikimedia.org/wiki/File:Deck_the_Hall_melody.png), traditional Welsh tune, from John Hullah’s *The Song Book* (1866).

The page renders each arrangement locally with Web Audio and caches it for replay. Keep the `music` folder beside `index.html` for MP3 fallback. The three earlier tracks (`bells.mp3`, `piano.mp3` and `jazz.mp3`) remain in the folder but are no longer in the menu.

## Rendering

The WebGL vertex shader animates static particle buffers, including 27,000 points for the foliage. The aurora uses a smaller render target. The stars, tree and village retain the scene resolution. The scene is capped at 1.6 million pixels to limit GPU load on large displays. The greeting and controls use the browser’s native text rendering.