
## Notes copied from Claude memory (2026-12-06)

## project_inkscape_divide_stroke_parallel

Inkscape extension built 2026-10-12: "Divide Stroke into Parallel Paths" (id maps_edge.divide_stroke_parallel), menu Extensions > Path Tools.

Location: `~/.var/app/org.inkscape.Inkscape/config/inkscape/extensions/divide-stroke-parallel/` (Flatpak Inkscape only, not copied to the dev build's `~/.config/inkscape/extensions`). Not in git.

What it does: each selected path is replaced by n paths (dialog value, default 2), each with stroke width W/n, offset so together they cover the original stroke band. New ids are `<original id>-<1..n>-<random>`, numbered left to right along the path direction. The original object is deleted.

Built for `/media/william/8TB-DRIVE/Projects/embroidery/military/military braid.svg`, object #path77 (24 wide stroke). A second file with the same name exists at `/media/william/8TB-DRIVE/Projects/Military Braid/military braid.svg`.

Test method that works: run the script with the Flatpak's Python, `flatpak run --command=sh org.inkscape.Inkscape -c "PYTHONPATH=/app/share/inkscape/extensions python3 <script> --id=<id> --n=<n> <copy.svg>"`, on a copy placed under `~/.var/app/org.inkscape.Inkscape/cache/` (the Flatpak cannot see the host /tmp). See [[project-inkscape-branch-out-and-back]] and [[feedback-test-on-copy-not-live-data]].

Known limits: where the original bends tighter than a new path's offset, that path comes to a point (a message says so). Line caps are kept as they are, so with square or round caps the divided band ends W/2 minus W/2n short of where the original stroke ended.

Status at checkpoint 2026-10-12 (late evening, US Central): headless-tested at n=2 and n=5 (new paths within 0.011 of the intended offset). Not yet tried in the Inkscape GUI by the user; no feedback received yet. Test copies left in `~/.var/app/org.inkscape.Inkscape/cache/divide-stroke-test/` (safe to delete, back up first per the standing rule).
