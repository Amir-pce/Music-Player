# Avalon

A music player interface in Persian, right-to-left, built as a single page with the
player logic inline rather than split across modules.

**[Live demo](https://amir-pce.github.io/Music-Player/)**

## What it is

A complete player UI — transport controls, track list, and the surrounding chrome — in
one 39 KB page. There is no backend and no audio library; the behaviour is written
against the browser's own audio element.

## Structure

```
index.html     the page and its player logic
css/
js/            Bootstrap and jQuery
Scripts/       jQuery builds
```

An honest note on the layout: the vendor libraries in `js/` and `Scripts/` are committed
rather than pulled from a CDN, which is why the repository is larger than the code in it.
That was deliberate — it runs with no network — but on a project starting today those
would be CDN links or a package manifest instead.

## Built with

HTML · CSS · JavaScript · jQuery · Bootstrap RTL

Static. Open `index.html`.
