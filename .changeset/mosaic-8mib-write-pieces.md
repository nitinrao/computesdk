---
"@computesdk/mosaic": patch
---

Write files over 8 MiB in 8 MiB pieces instead of 6 MiB, the most one Mosaic files call takes, so large writes make about a quarter fewer requests.
