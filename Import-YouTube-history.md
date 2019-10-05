WIP

You can import your YouTube history associated to your account.

To do that you first need to export your history:

1. Open [this page](https://takeout.google.com/settings/takeout?pli=1).
2. Click `Deselect all`.
3. Scroll to `Youtube` and check it.
4. Click on `Multiple Formats`, scroll to `History` and switch it to `JSON`.
5. Click on `All YouTube data included` and only check `history`.
6. Click on `Next Step`.
7. Choose what you want in there and then click `Create archive`.
8. Wait for the mail to arrive and download the archive.
9. Open the archive and extract the file `watch-history.json` that should be in `Takeout/YouTube/history`.
10. Open the extension (YouTubeTracker) settings and click the `Import YouTube history` button.
11. Select the `watch-history.json` file.