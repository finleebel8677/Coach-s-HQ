# PlayCall

**Study the game. Design the game. Coach the game.**

PlayCall is an iPhone-first NFL coaching study and play-design tool. The app is published from this repository using GitHub Pages.

## Current build
- Daily Play install with route diagram and coaching breakdown
- Playbook saved locally in the browser
- Play designer with formations, personnel, offense/defense players, route/block drawing, notes, flip, and save/open
- Portrait app navigation; play designer is designed for landscape use

## GitHub Pages
The app is a single static `index.html` and requires no build step.

In the repository, open **Settings → Pages**. Set the source to **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub will publish the site at:

https://finleebel8677.github.io/Coach-s-HQ/

The first deployment can take a few minutes.

## Notes
Playbook entries are stored in localStorage on the device/browser where they are created. They are not yet synced between devices. This is an early working foundation; the next iterations should improve the editor's touch controls, route editing/dragging, playback, and playbook organization.
