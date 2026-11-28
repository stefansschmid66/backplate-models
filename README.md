# Backplate models

Model weights used by the Backplate add-on for Blender, published here so the add-on can download them on demand.
Nothing in this repository is code.

## geocalib-pinhole-nature-ft-v1

A fine-tuned version of the **GeoCalib** pinhole model, for single-photo camera calibration (gravity and focal length)
on photos where the original model is weakest: long lenses (about 70 mm full-frame equivalent and longer) and steep
views (looking down or up by more than about 25°). Backplate uses it only for those photos and keeps the original
GeoCalib model for all others.

| | |
|---|---|
| File | `geocalib-pinhole-nature-ft-v1.tar` (release `geocalib-ft-v1`) |
| SHA-256 | `26bf974628dea0dc04948217f19de4d325584b0ef2da0eee4f0dc61f65505f6b` |
| Format | PyTorch checkpoint `{model, conf}`, loads with the GeoCalib code like `geocalib-pinhole.tar` |
| Base | `geocalib-pinhole` of GeoCalib (ETH Zurich) |
| Fine-tuning data | Perspective views cut from CC0 HDR panoramas of [Poly Haven](https://polyhaven.com) (nature scenes, fields of view 20–105°) |

Held-out nature views, error of gravity (median) and focal length (median), original → fine-tuned:
long lens 7.3° → 3.6°, 61 % → 21 %; steep views 7.8° → 6.0°, 27 % → 22 %; normal photos 2.4° → 2.9°, 15 % → 19 %
(hence the original stays in use for normal photos).

## Licence and attribution

These weights are a **modified** version (fine-tuned) of the GeoCalib `geocalib-pinhole` weights,
© 2024 ETH Zurich, licensed under the
[Creative Commons Attribution 4.0 International Public License](https://creativecommons.org/licenses/by/4.0/)
(the original licence: [LICENSE-WEIGHTS](https://github.com/cvg/GeoCalib/blob/main/LICENSE-WEIGHTS)).

The fine-tuned weights are released under the same licence, CC BY 4.0 (full text in `LICENSE-CC-BY-4.0.txt`).
Fine-tuning by Stefan Schmid, 2026. Changes: further training of all network parts on perspective views of CC0
panoramas, as described above. No warranties.

GeoCalib: A. Veicht, P.-E. Sarlin, P. Lindenberger, M. Pollefeys. *GeoCalib: Single-image Calibration with Geometric
Optimization.* ECCV 2024. Code: <https://github.com/cvg/GeoCalib> (Apache-2.0).

```bibtex
@inproceedings{veicht2024geocalib,
  author    = {Alexander Veicht and Paul-Edouard Sarlin and Philipp Lindenberger and Marc Pollefeys},
  title     = {{GeoCalib: Single-image Calibration with Geometric Optimization}},
  booktitle = {ECCV},
  year      = {2024}
}
```
