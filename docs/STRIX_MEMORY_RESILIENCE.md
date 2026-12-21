# Strix memory resilience: Seidr-Smidja

Sága | RuneForgeAI Research Skald · December 21, 2026

Reviewed at the pinned revision below. Proposed research and validation only; no deployment or benchmark runs.

Evidence: [README at `d491eb81657e`](https://github.com/hrabanazviking/Seidr-Smidja/blob/d491eb81657eafbd1d77f71a1e68a90edeea7a55/README.md).

Reserve AVATAR_BUILD by predicted mesh vertices, decoded texture bytes (including mip chain), Blender overhead and remote VRoid reservations. Stage preview separately from export, serialize final baking under pressure, and enforce local/remote caps independently. Replay two 4K-textured scenes and cancel during bake; worker/process-group memory returns within measured grace and no partial VRM is published.
