# MultiRecoveryBuilder

[Türkçe](README_TR.md) | **English**

A GitHub Actions workflow that builds **OrangeFox, TWRP, PBRP and SHRP** recoveries from a single place. No PC needed: pick your device tree and manifest branch, hit **Run workflow**, and the outputs are uploaded as a Release.

## What is it for?

- Builds four recovery projects from one workflow: **OrangeFox**, **TWRP**, **PBRP**, **SHRP**
- Pick the manifest branch from a list (Android 5.1 up to 14.1, depending on the project)
- Optionally use your own manifest URL and branch (Custom manifest)
- Supports private device trees
- Optionally applies the Samsung OneUI 7 reboot patch
- Can run a missing-library check (LDCHECK)
- Uploads the results to a **Release** automatically when the build finishes

## Outputs

Every build uploads the following files to the Release:

| File | Purpose |
|---|---|
| `*.img` | Raw recovery/boot/vendor_boot image |
| `*-flashable.zip` | Flash via "Install" from an existing custom recovery |
| `*-odin.tar` | Flash with Odin in the AP slot (Samsung) |
| `*-fastboot.zip` | PC package: img, fastboot tools, `flash.bat` and `flash.sh` |
| MD5 list | In the Release description |

> The flashable zip is unsigned and finds the target partition (recovery / boot / vendor_boot) automatically. Make a backup before flashing to your device.

## Usage

1. **Fork** this repository (the workflow only runs when started by the repo owner).
2. If your device tree is private, add a secret named `OZEL_TOKEN` under **Settings → Secrets and variables → Actions** (a GitHub Personal Access Token with read access to the tree repo is enough).
3. Open the **Actions** tab, select the workflow and click **Run workflow**.
4. Fill in the fields:

| Field | Description |
|---|---|
| `RECOVERY` | OrangeFox / TWRP / PBRP / SHRP |
| `MANIFEST_BRANCH` | Manifest branch. Choose the entry that starts with your project name (e.g. `TWRP: twrp-12.1`) |
| `CUSTOM_MANIFEST` | If ticked, the branch list is ignored and the two fields below are used |
| `CUSTOM_MANIFEST_URL` | Custom manifest URL (`https://...`). Empty means the project's default |
| `CUSTOM_MANIFEST_BRANCH` | Custom manifest branch (e.g. `twrp-14.1`) |
| `DEVICE_TREE` | Device tree URL (`https://...`) |
| `DEVICE_TREE_BRANCH` | Device tree branch |
| `PRIVATE_TREE` | If ticked, the tree is cloned with `OZEL_TOKEN` and the tree link is hidden in the release |
| `BUILD_TARGET` | `boot`, `recovery` or `vendorboot` |
| `PATCH_REBOOT` | Samsung OneUI 7 reboot patch |
| `LDCHECK` / `LDCHECKPATH` | Missing-library check and the file path to check |

5. When the build finishes, download the files from the **Releases** section.

## Supported branches

- **OrangeFox:** 14.1, 13.0, 12.1, 11.0, 10.0, 9.0, 8.1, 7.1, 6.0
- **TWRP:** twrp-12.1, 11, 9.0, 8.1, 7.1, 6.0, 5.1
- **PBRP:** android-12.1, 11.0, 10.0, 9.0, 8.1, 7.1, 6.0
- **SHRP:** shrp-12.1, v3_11.0, v3_10.0, v3_9.0

For a branch that is not in the list, use the **Custom manifest** option. Branches for Android 10 and below are built automatically in legacy (Python 2) mode.

## Tips

- If the project and the manifest branch do not match, the workflow fails immediately. Make sure `RECOVERY` and `MANIFEST_BRANCH` point to the same project.
- If paths starting with `OF_` in your device tree are quoted (`OF_FL_PATH1 := "/sys/..."`), the workflow fixes them automatically during the build. Keeping the tree itself unquoted is still cleaner.
- A build can take 1-2 hours. The workflow timeout is 330 minutes.
- Samsung devices usually use Odin (`*-odin.tar`). The fastboot package is mostly for other brands.
- If you get an error, download the log from Actions and look at the step where it failed. Most problems come from the device tree.
- To use LDCHECK, the `tools/` folder must contain the `ldcheck` and `libneeds` files.

## Contributing

Contributions are welcome:

1. Fork the repository
2. Create a new branch (`git checkout -b new-feature`)
3. Commit your changes
4. Push your branch and open a **Pull Request**

Use the **Issues** section to report bugs or make suggestions. When reporting a bug, please include the recovery, the manifest branch and the error line from the log; it makes things much easier.

## Credits

- [OrangeFox Recovery Project](https://orangefox.download/): sync scripts and recovery source code
- [TWRP](https://twrp.me/) and [minimal-manifest-twrp](https://github.com/minimal-manifest-twrp): minimal manifests
- [PitchBlack Recovery Project](https://github.com/PitchBlackRecoveryProject): PBRP manifest
- [SHRP](https://github.com/SHRP): SHRP manifest
- [rokibhasansagar/slimhub_actions](https://github.com/rokibhasansagar/slimhub_actions): runner disk cleanup
- [pierotofy/set-swap-space](https://github.com/pierotofy/set-swap-space): swap space
- [softprops/action-gh-release](https://github.com/softprops/action-gh-release): Release upload
- [lazycodebuilder](https://github.com/lazycodebuilder): action builder

## License

This project is licensed under the [MIT License](LICENSE) & [OLI88WRLD](https://oli88.com.tr/license). The recovery projects being built (OrangeFox, TWRP, PBRP, SHRP) are subject to their own licenses.

---

> This project is unofficial and is not affiliated with the recovery projects mentioned. You are responsible for any flashing you do on your device.
