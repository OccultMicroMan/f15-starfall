# Kettenkrad 104 (5-seat) files

- **kk104.obj / kk104_link.obj / kk104_albedo.jpg / kk104_normal.jpg** - built from the supplied Kettenkrad
  model: chassis stretched 30 cm and widened 15 cm, tracks rebuilt from one link (kk104_link.obj) along the
  longer path in kk104_track.json, fender cushions added for the two extra riders. Textures cut to 1024
  (Starfall loads URL textures into 1024 render targets), AO baked into the albedo, normal map green flipped.
- **Sounds** - reused from this repo: engine loops/start/stop/horn/shift from goldwing/sounds (six-cylinder
  recordings, credits in goldwing/CREDITS.md), track roll from tiger/sounds.
- **kk104_lo.obj / kk104_link_lo.obj** - the same model decimated in Blender for Starfall (61k -> 17k triangles,
  track link 520 -> 90) so it builds within other players' CPU budget.
