# Remappr device template

Build Remappr firmware for your own keyboard on GitHub, without installing a
toolchain. Your repo holds one `device.json` describing the hardware; every
push builds the firmware and leaves a zip to download.

## Use it

1. **Use this template** (button above) to make your own repo.
2. Edit `device.json`: the controller, the matrix pins, the key layout. The
   sample is a 4x4 macropad on a Pro Micro nRF52840.
3. Commit and push. The **Actions** tab shows the build; a bad `device.json`
   fails in seconds with the error marked on the file.
4. Open the finished run and download the `firmware-<device>-<version>`
   artifact. The run's summary shows the image sizes and how to flash.

## Flash it

The zip holds:

| File | Use |
|---|---|
| `*.remappr-fw` | Update a device that already runs Remappr: install it from the Remappr app. |
| `*.uf2` | UF2 boards (Pro Micro, nice!nano...): double-tap reset, copy the file to the drive that appears. |
| `*.hex` | A blank chip, with a debug probe. |
| `bundle/` | The devicetree board-gen wrote from your `device.json`. |
| `build-info.json`, `SHA256SUMS` | Which firmware and tools built it. Attach the zip to a bug report. |

The keymap is not in this repo: set it in the Remappr app after flashing.

## Write the devicetree yourself

For hardware `device.json` cannot describe yet, commit a bundle instead of
`device.json`: `build.json` beside `boards/shields/<shield>/` (start from the
`bundle/` folder of any build). Then change two lines in
`.github/workflows/build.yml`:

```yaml
      mode: bundle
      path: my-bundle        # the folder holding build.json
```

## Firmware version

`@main` in `.github/workflows/build.yml` builds the latest firmware. To build
another version, change both `@main` and add `firmware_ref` with the same ref:

```yaml
    uses: Remappr/firmware/.github/workflows/build-user-config.yml@v1.2.0
    with:
      firmware_ref: v1.2.0
```
