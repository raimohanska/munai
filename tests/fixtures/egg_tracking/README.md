# Egg tracking fixtures

Small grayscale crops retained with the owner's standing permission, at the
detector's measurement scale. No timestamps, camera
overlay, hen identities, or deployment configuration are included.

- `clear_shell`, `straw_crossing`, `removed_shell`: one area before and after pickup.
- `wall_a`, `wall_b`, `wall_c`: three eggless views for estimating the wall in the test.
- `wall_straw`: a separate eggless view with straw crossing the wall.
- `wall_and_shell`: a wider view with one egg and the same wall at the right edge.
- `prior_shell`, `bare_straw`, `fresh_shell`, `after_pickup`: aligned crops
  covering a previous egg, empty bedding, a new egg nearby and its removal.
- `small_single`, `small_rolled`, `small_pair`, `small_removed`: a small shell
  moving, a touching pair and the clear bedding after pickup.

These are regression inputs, not recognition references or a training dataset.
Only strict ellipse detections may acquire eggs; straw fragments may retain an
already confirmed track but must not create one.
