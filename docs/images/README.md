# README screenshots

The root README already displays `mt5-raspberry-pi4.png` from this folder.
The supplied PNG is a labelled placeholder, not a screenshot or test record.

## Replace the placeholder

1. Capture your working MT5 browser desktop on the Raspberry Pi.
2. Hide account numbers, balances, usernames, passwords, and other private data.
3. Save the image as `mt5-raspberry-pi4.png` and replace the file in this folder.
4. In the root README, update the image alt text to describe the real screenshot
   and remove the italic placeholder caption.
5. Upload/commit the image and README together, preserving the folder path.

The root README image tag can then be:

```html
<img src="docs/images/mt5-raspberry-pi4.png" alt="MetaTrader 5 running on Raspberry Pi 4" width="900">
```

The path is relative to the root README. The spelling, filename extension, and
capitalization must match the uploaded image. Renaming a JPEG to `.png` does not
convert its format; export a PNG or update the filename and README path together.

## Add another screenshot

Place the new file in this folder. For example, after adding a real
`portainer-stack.png`, insert this into the root README:

```markdown
![MT5 ARM64 container in Portainer](docs/images/portainer-stack.png)
```

Only add an image reference once its image file exists. Keep the original
private captures outside this repository. The root `.gitignore` also excludes
the `screenshots/private/` folder.

[Back to the project README](../../README.md).
