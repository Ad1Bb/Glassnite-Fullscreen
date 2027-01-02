<h1 align="center">Glassnite</h1>

<p align="center"><b>Frosted-glass fullscreen theme for Playnite 10.</b></p>

<p align="center">
  <a href="https://github.com/Ad1Bb/Glassnite-Fullscreen/releases/latest">Download v1.5.0</a> ·
  <a href="https://github.com/Ad1Bb/Glassnite-Fullscreen/issues">Report an issue</a> ·
  <a href="https://github.com/Ad1Bb/Glassnite-Desktop">Glassnite Desktop</a>
</p>

<p align="center">
  <img src="docs/screenshots/main-screen.jpg" alt="Glassnite main screen">
</p>

**Your game library behind frosted glass.** Three translucent glass panels sit over your game's own background art: the game list on the left, the cover in the middle, and the game logo, notes and description on the right. Open a game and the panels smoothly morph into a borderless details view with playtime, HowLongToBeat, achievements, screenshots, Feelings! notes and the full description. Built for controllers and couch play, with crisp focus from across the room and a pure XAML footprint of ~143 KB.

## Highlights

- **Frosted glass over your artwork.** Glass panels blur your game's own background on the fly, paired with automatic backdrop dimming so bright wallpapers stay readable.
- **Six game list styles** — from a clean compact list to large icons, capsules, backdrop rows, backdrop cards and detail cards.
- **Three glass tones.** Clear, smoked or dark glass, switched live with zero restarts.
- **Clean, borderless details.** HowLongToBeat, achievements, screenshots, Feelings! notes and game info sit directly on the glass separated by crisp 1 px hairline dividers, collapsing cleanly when empty.
- **Built-in Glassnite Options.** A dedicated glass overlay over the two right panels with full controller navigation, a live un-dimmed game list on the left, and built-in release update notifications.
- **Full-screen screenshot zoom & wide description.** Press `A` / `Enter` on the screenshot gallery to zoom full screen, or on the description to expand it across the bottom panel.
- **Large text mode** for living-room TVs.
- **One unified look everywhere.** Menus, filters, settings, dialogs, keyboard input and notifications all share the same glass aesthetic.
- **Works out of the box.** Pure XAML theme (~143 KB); every extension is optional.

## Game details

Open any game to transition into the borderless details view: a vertical game-icon rail on the left (`LB`/`RB` switches games), cover and actions in the center, and two glass panels on the right with HowLongToBeat, achievements, Feelings!, screenshots and description.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/details-sekiro.jpg" alt="Game details – Sekiro"><br><sub>Borderless details with HLTB, Achievements, Feelings! and screenshots</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/details-disco.jpg" alt="Game details – Disco Elysium"><br><sub>Automatic dimming keeps light artwork readable</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/details-panels-closeup.jpg" width="820" alt="Details top panel close-up">
  <br><sub>Up close: HowLongToBeat · Playnite Achievements · Feelings! verdict &amp; session note</sub>
</p>

<p align="center">
  <img src="docs/screenshots/details-screenshot-zoom.jpg" width="760" alt="Full-screen screenshot zoom">
  <br><sub>Full-screen screenshot zoom (<code>A</code> / <code>Enter</code> / click on the gallery)</sub>
</p>

## Glassnite Options

An optional companion extension shared by **Glassnite Fullscreen** and **Glassnite Desktop**, attached directly to every release. Once installed, a dedicated sliders button appears at the top of the left card (separated from Playnite's menu icons). Opening it displays a glass overlay over the two right panels so your game list stays bright and updates live as you change settings — with full controller navigation (`B` or `Esc` closes) and built-in update notifications.

<p align="center">
  <img src="docs/screenshots/glassnite-options.jpg" alt="Glassnite Options overlay with live game list preview">
</p>

| Option | Choices | Default |
|---|---|---|
| Glass tone | Clear glass, Smoked glass, Dark glass | Clear glass |
| Text size | Normal, Large | Normal |
| Blur behind cards | Low, Medium, High | Medium |
| Performance | Quality, Speed (no blur or window shadows) | Quality |
| Game list style | Standard, Large icon, Capsules, Backdrop rows, Backdrop cards, Detail cards | Backdrop rows |
| Launcher icon watermark | Off, On | Off |
| HLTB on main screen | Main story, Main + extras, 100%, Hidden | Main story |
| Game list in details | On, Off | On |

## Customization & menus

### Six game list styles

<table>
  <tr>
    <td width="33%" align="center"><b>Standard</b><br><img src="docs/screenshots/list-standard.jpg" alt="Standard list"></td>
    <td width="33%" align="center"><b>Large icon</b><br><img src="docs/screenshots/list-large-icon.jpg" alt="Large icon list with Feelings!"></td>
    <td width="33%" align="center"><b>Capsules</b><br><img src="docs/screenshots/list-capsules.jpg" alt="Capsules list"></td>
  </tr>
  <tr>
    <td width="33%" align="center"><b>Backdrop rows</b><br><img src="docs/screenshots/list-backdrop-rows.jpg" alt="Backdrop rows list"></td>
    <td width="33%" align="center"><b>Backdrop cards</b><br><img src="docs/screenshots/list-backdrop-cards.jpg" alt="Backdrop cards list"></td>
    <td width="33%" align="center"><b>Detail cards</b><br><img src="docs/screenshots/list-detail-cards.jpg" alt="Detail cards list"></td>
  </tr>
</table>

### Three glass tones

<table>
  <tr>
    <td width="33%" align="center"><b>Clear glass</b><br><img src="docs/screenshots/glass-clear.jpg" alt="Clear glass"></td>
    <td width="33%" align="center"><b>Smoked glass</b><br><img src="docs/screenshots/glass-smoked.jpg" alt="Smoked glass"></td>
    <td width="33%" align="center"><b>Dark glass</b><br><img src="docs/screenshots/glass-dark.jpg" alt="Dark glass"></td>
  </tr>
</table>

### Filters & game menu

<table>
  <tr>
    <td width="50%" align="center"><b>Filters</b><br><img src="docs/screenshots/menu-filters.jpg" width="320" alt="Filters panel"></td>
    <td width="50%" align="center"><b>Game menu</b><br><img src="docs/screenshots/menu-game.jpg" width="320" alt="Game menu"></td>
  </tr>
</table>

## Requirements & optional extensions

Requires **Playnite 10** (Fullscreen Theme API `2.10.0`). Every extension below is optional — Glassnite adapts cleanly and leaves no empty boxes when an extension is not installed.

| Extension | Author | What it adds | Without it |
|---|---|---|---|
| [Glassnite Options](https://github.com/Ad1Bb/Glassnite-Fullscreen/releases/latest) | Ad1Bb | Live glass settings overlay with controller support, automatic dimming for bright wallpapers, and release update notifications. One `.pext` powers both Fullscreen and Desktop | The theme runs on its defaults |
| [Splash Plus](https://github.com/Ad1Bb/Splash-Plus) | Ad1Bb | Animated launch screen with the game's artwork, cover and logo in 20 styles; closes automatically when the game appears | Playnite's default launch screen |
| [Extra Metadata Loader](https://github.com/darklinkpower/PlayniteExtensionsCollection) | darklinkpower | Game logos on the main screen and in game details | Game title and cover art take its place |
| [HowLongToBeat](https://github.com/Lacro59/playnite-howlongtobeat-plugin) | Lacro59 | Completion times and progress bars on the main screen and in details | Game info fills the space automatically |
| [Playnite Achievements](https://github.com/justin-delano/PlayniteAchievements) | justin-delano | Achievement progress, latest unlock and virtualized badge strip in game details | Game info fills the space automatically |
| [Screenshot Utilities](https://github.com/HerrKnarz/Playnite-Extensions) | HerrKnarz | Screenshot gallery and full-screen zoom in game details (with a provider such as Screenshot Utilities Steam Provider) | Falls back to Steam Store Screenshots Viewer or the game logo |
| [Steam Store Screenshots Viewer](https://github.com/darklinkpower/PlayniteExtensionsCollection) | darklinkpower | Lightweight alternative screenshot gallery with on-demand async full-size zoom | The game logo takes its place |
| [Feelings!](https://github.com/Ad1Bb/Playnite-Feelings) | Ad1Bb | Game archetype line under list titles, plus verdict quote and session note on the main screen and in game details | Clean default layout with no empty space |

**Glassnite Options** (`.pext`) is attached to every release alongside the theme. **Splash Plus** and **Feelings!** are available on their GitHub Releases pages; the remaining extensions are available in Playnite's add-on browser.

## Installation

1. Download `Glassnite_1_5_0.pthm` and `GlassniteOptions_1_5_0.pext` from [the latest release](https://github.com/Ad1Bb/Glassnite-Fullscreen/releases/latest).
2. Drag each file onto the Playnite window (or open it with Playnite) and confirm installation.
3. Select **Glassnite** as the fullscreen theme: in Fullscreen under **Settings → Visuals**, or in Desktop under **Settings → Appearance → Fullscreen**. Restart Fullscreen if Playnite asks.

> **Upgrading from 1.0.0:** Glassnite 1.5.0 uses **Glassnite Options** instead of *Theme Options*. You no longer need *Theme Options* for Glassnite (and if you also use Glassnite Desktop, the same `GlassniteOptions_1_5_0.pext` powers both modes).

To install manually, extract the `.pthm` file (it is a ZIP archive) into `Themes\Fullscreen\Glassnite` in your Playnite data folder.

## Languages

12 languages: English, Chinese (Simplified), Spanish, Portuguese (Brazil), Russian, Japanese, German, French, Italian, Polish, Ukrainian and Czech. Glassnite follows Playnite's interface language and reuses Playnite's built-in translations wherever available, falling back to English for custom labels.

New translations are welcome via pull request: copy `Localization/en_US.xaml`, rename it to the Playnite language code (e.g. `de_DE.xaml`) and translate the entries.

## License

Glassnite by Ad1Bb is released under the [MIT License](LICENSE).

Built on Playnite's default fullscreen theme, © Josef Nemec, also under the MIT License. Uses the Windows system font `Segoe UI` and bundles no third-party fonts.

---

Glassnite is a fan-made theme. It is not affiliated with or endorsed by Playnite or any other company. Game art in the screenshots belongs to its owners. All product names are trademarks of their owners.

<h3 align="center">
  <a href="https://github.com/Ad1Bb/Glassnite-Fullscreen/releases/latest">Download Glassnite 1.1.0</a>
</h3>
