# Voxel game experiments

Single-file browser experiments. Open any `index.html` in a browser (phone or computer).

- `voxel-valley/` — scenic voxel valley; block size Big, 1/8, 1/27; a hiker by a campfire.
- `creek-sandbox/` — **fallback v1** (kept as it was): dig, build, water, rain, erosion and slumping on a creek; Big, 1/4, 1/8 blocks; voxel fox.
- `creek-world/` — endless creek land at 1/8 blocks: the 3 x 3 tiles (144 m) around the fox are loaded, fog hides the edge, changed tiles are remembered (about 94 KB each) and come back when you return. Fox built from smooth shapes at 3x finer blocks, with a walk cycle.
