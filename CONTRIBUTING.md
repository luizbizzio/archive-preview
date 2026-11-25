# Contributing to Archive Preview

Open [`archive-preview.wh.cpp`](archive-preview.wh.cpp) as a local mod in Windhawk and compile it there. The [README](README.md) describes supported formats and the Preview Pane workflow.

## Review a change

- Use small ZIP and other supported fixtures with nested paths, Unicode names, and empty folders. Include a damaged archive when changing error handling.
- Check browsing, preview refresh, drag and drop, and external extraction separately. Verify that switching away from an archive closes the preview cleanly.
- For changes that create temporary files, check cleanup after both success and cancellation. Use synthetic archives to test how extraction handles unusual paths.

In the pull request, include the Windows build, Windhawk version, archive format, and the exact Explorer action or setting you exercised.
