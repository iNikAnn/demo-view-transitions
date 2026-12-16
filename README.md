# demo-view-transitions

An Astro demo of cross-document View Transitions. A card cover grows into a post cover and looks like one image: no stretching, no fading.

https://github.com/user-attachments/assets/fd167665-c9f7-43b8-acf8-a737876fab6c

**[Live demo](https://inikann.github.io/demo-view-transitions/)**

## What it shows

- **No extra snapshots.** The browser only captures the card you clicked. This uses the new `:navigation-source` pseudo-class, so there is no JavaScript to name the element and the other cards are left alone.
- **Loading state.** While the next page loads, the clicked card shows a loading effect. It also uses `:navigation-source`, so only that card reacts.

## Requirements

| Browser | Version |
| --- | --- |
| Chrome / Edge (desktop) | 156+ |
| Chrome (Android) | 159+ |

## Resources

- [CSS Navigation Matching (spec draft)](https://drafts.csswg.org/css-navigation-1/)
- [`:navigation-source` browser support (caniuse)](https://caniuse.com/wf-navigation-source)
