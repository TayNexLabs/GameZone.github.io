# GameZone

GameZone is a static browser-games portal prepared for GitHub Pages. It includes the original eight games, the repaired NEON RUSH 3D and ENDLESS RUNNER 3D files, METRO DASH 3D, and a separate library containing 61 additional locally implemented games.

## Deploy
Upload the contents of this folder to the root of your GitHub Pages repository. All game paths are relative so the site works from a project subpath.

## Features
- Arabic, English, French and Spanish interface languages on the main GameZone page
- Responsive categories, search and favorites
- Game information, controls, ratings, likes/dislikes and comments
- About and FAQ sections
- Extra library with 61 additional local games
- Local browser storage for preferences and feedback

## Important
Ratings, reactions and comments are stored in each visitor's browser using localStorage. They are not shared across visitors. Shared community feedback requires a backend and database. The additional library is a separate page and its interface is currently in English.

TayNexLabs — Développé par Tayeb Amraoui.

## Player issue reports
The in-game report form is configured for `davidfratasi.04@gmail.com` using FormSubmit (`https://formsubmit.co`). FormSubmit may require the mailbox owner to confirm the first incoming activation email before reports are delivered. Reports include the game title and the player's written description. This uses a third-party service; do not enter sensitive personal information in reports.

## Unified game catalogue
The main GameZone home page loads the locally bundled TayNexLabs Arcade catalogue and presents its locally playable games alongside the original GameZone games. Selecting an additional game opens its player inside the main GameZone game window; the separate catalogue page is not used as the player's browsing destination.
