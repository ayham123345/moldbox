# Foot Mold Box Generator

Website: https://ayham123345.github.io/moldbox/

- View resin-printable foot mold boxes in 3D: pull apart, section, see-through, download each piece as STL.
- Open your own STL files (they stay on your computer).
- Sign in to make your own box from a foot skin STL: **split only is free** (3 per day), the **full mold** (gyroid
  walls, seals, M6 screws) costs $5. Your skins and boxes are private to your account.

Pieces are stored as `.mbx.gz` (gzip of `MBX1`, uint32 vertex count, uint32 triangle count, float32 xyz, uint32
indices): the exact triangles of the STL, about 5× smaller. The page rebuilds the STL when you download a piece.
