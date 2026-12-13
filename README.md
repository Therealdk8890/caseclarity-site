# CaseClarity website

The [CaseClarity site](https://caseclarity.app/) introduces the Mac drafting
workflow, shows the evidence vault and guided roadmap, and links to the
[Mac App Store listing](https://apps.apple.com/app/id6757937480).

## Preview locally

The page is plain HTML with static images. From the repository root, use
Python 3 to serve it on your machine.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the preview](http://127.0.0.1:8000/) and check the navigation and
screenshots at desktop and phone widths. Stop the server with Ctrl+C.

## Update the page

Edit [index.html](index.html) and keep new images in [assets](assets/).
Use fictional case data in screenshots. Check the App Store, privacy,
terms and support links before publishing.

The header icon currently references `../Resources/CaseClarityAppIcon-1024.png`.
That file is outside this checkout, so a standalone preview will lack the icon.
