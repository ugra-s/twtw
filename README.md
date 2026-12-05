# GIF2Sticker V6 (arm64 Android 10+)
This revision replaces native video decoding with a locally executed FFmpeg CLI built from official FFmpeg and libwebp sources by GitHub Actions. Preview uses Android ImageDecoder on the resulting animated GIF. Original MP4 export does not require successful conversion. Sticker exports target 512×512 animated WebP under 500,000 bytes and up to 9.8 seconds; WhatsApp requires three stickers in a pack. GIF preview/export is limited to 60 seconds. No third-party executable is downloaded precompiled. FxTwitter is still used for public post lookup.

## Update an existing repository
Drag the `app` directory from this ZIP into the root GitHub upload page (preserve directory paths), commit. Then replace `.github/workflows/build.yml` using the included workflow file, commit. The first intermediate build may be unusable until the workflow is replaced. Download artifact `GIF2Sticker-V6-APK` after the final build succeeds. Install on arm64 phone; debug signing can differ between runners, so uninstall only if necessary (local sticker packs will be lost). Test local MP4 import, link fetch, GIF preview/export, then three stickers and WhatsApp import. The UI remains the existing gradient-based interface; a Liquid Glass redesign is not included in this functional revision.

## Testing status
Desktop FFmpeg conversion of the user's supplied 24-frame MP4 succeeded; Android cross-build, executable launch, and WhatsApp import are not verified in this environment. Build workflow prints the native ELF metadata and checks that the executable is inside the APK. Check logs if any step fails.

## Third-party code
FFmpeg 7.1.2 (LGPL 2.1 or later configuration) and libwebp 1.5.0 (BSD-style) are built from the upstream source archives named in the workflow. Build recipe and source URLs are in `.github/workflows/build.yml`. Upstream license files are copied into the APK. For redistribution, review LGPL source and relinking obligations before distributing the APK.
