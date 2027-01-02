# Developer site for Pavan Srivatsav Valluru's Android games

This repository is the source of <https://pavansrivatsav.github.io>, the developer website listed on Google Play for the puzzle games published by Pavan Srivatsav Valluru. It holds the home page, the privacy policy of each game and the `app-ads.txt` file that ad networks read.

The site is plain HTML with no build step. GitHub Pages serves the `main` branch as it is.

## What is published

| Path | Page |
| --- | --- |
| `/` | Home page |
| `/app-ads.txt` | Authorized ad sellers for the games |
| `/tadka-sort/privacy/` | Privacy policy of Tadka Sort: Color Puzzle |
| `/rangoli-words/privacy/` | Privacy policy of Rangoli Words |
| `/rangkari-blocks/privacy/` | Privacy policy of Rangkari Blocks |
| `/charkhi/privacy/` | Privacy policy of Charkhi |
| `/bidri-tiles/privacy/` | Privacy policy of Bidri Tiles |
| `/moti-pop/privacy/` | Privacy policy of Moti Pop |
| `/pathshala-puzzles/privacy/` | Privacy policy of Pathshala Puzzles |
| `/kolam-loop/privacy/` | Privacy policy of Kolam Loop |
| `/mossgold/privacy/` | Privacy policy of Mossgold |
| `/mithai-box/privacy/` | Privacy policy of Mithai Box |
| `/darbar/privacy/` | Privacy policy of Darbar |
| `/bahi-khata-sums/privacy/` | Privacy policy of Bahi-Khata Sums |
| `/thappa-blocks/privacy/`, `/block-print-puzzle/privacy/` | Send visitors to the Rangkari Blocks policy (the game's old names) |

Each game has one folder named after the game, with its pages inside:

```
index.html                         home page
app-ads.txt                        must stay at the root of the site
<game>/privacy/index.html          privacy policy of one game
```

## About the repository name

The repository is named `PavanSrivatsav.github.io` because GitHub Pages serves a site at the root address `https://<user>.github.io` only from a repository with exactly that name. Google Play and AdMob look for `app-ads.txt` at the root of the developer website, so the name has to stay.

## Changing a page

1. Edit the HTML file on a branch and open a pull request.
2. For a privacy policy, update the effective date at the top of the page when the text changes.
3. After the merge, GitHub Pages publishes the change within a few minutes. Open the live page to confirm it.

Links to these pages are stored in the Google Play listing of each game and in AdMob. Do not move or rename a published page without leaving the old address working.

## Adding a game

1. Add `<game>/privacy/index.html`, using an existing policy as the layout.
2. Add the game to the home page and to the table above.
3. Use `https://pavansrivatsav.github.io/<game>/privacy/` as the privacy policy link in the Play Console.

`app-ads.txt` has one line per ad account, not per game, so a new game in the same AdMob account needs no change there.

## Earlier address of the Tadka Sort policy

The Tadka Sort policy was first published at `https://pavansrivatsav.github.io/tadka-sort-legal/privacy/` from a separate repository. That address stays in place and points here.

## Contact

Questions about a game or its privacy policy go to the contact address shown in that game's policy and on its Google Play page.
