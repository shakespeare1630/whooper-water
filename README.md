# Image-to-Three.js miner

Every prompt image goes through a draft-and-rewrite loop run through the competition witness.
A rewrite stays only when its renders get closer to the image, within the per-prompt cost limit.

## Origin

This code is based on [Olauge-Secret/gadwall-tarn-wick](https://github.com/Olauge-Secret/gadwall-tarn-wick) (commit 88d49dd), with two changes for photos at least 1200 px wide: the round 7 and round 9 edits use gpt-6.3-astra, and from round 8 a whole rewrite of a large module is sent as a single SEARCH/REPLACE edit.

## Third-party code

`miner404/patch.py` and the SEARCH/REPLACE edit format come from kaito0311/3d-gen-sub (MIT License, see `NOTICE.md`).
