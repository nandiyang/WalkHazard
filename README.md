# WalkHazard: A Benchmark for Sidewalk Hazard Reconstruction from Consumer Phone Captures

[Nandi Yang](#)<sup>1,\*</sup>, [Zhizheng Liu](https://bosmallear.github.io/)<sup>1,\*</sup>, [Liu Liu](https://lyons66.github.io/)<sup>2</sup>, [Bolei Zhou](https://boleizhou.github.io/)<sup>1</sup>

<sup>1</sup> University of California, Los Angeles, <sup>2</sup> Massachusetts Institute of Technology, <sup>\*</sup> Equal contribution

**[Project page](https://vail.cs.ucla.edu/WalkHazard/)** | **Paper (coming soon)** | **Dataset (coming soon)**

> **Status:** the dataset and evaluation code are being prepared for release. ⭐ Star or 👀 watch this repository to be notified when they are available.

## About

Sidewalk hazards such as lifted slabs, wide cracks, and broken pavement determine the safety and comfort of pedestrians, wheelchair users, and delivery robots. WalkHazard asks whether a reconstruction from a consumer phone capture contains the hazard a survey-grade laser scan sees.

The benchmark pairs a terrestrial laser scan (TLS) reference with iPhone captures (RGB video, LiDAR depth, ARKit poses) at 17 hazard spots across twelve sites in Los Angeles. It grades hazards in ADA-derived tiers, scores twelve reconstruction methods per frame and per spot, and measures how each reconstruction changes a robot's traversal success in simulation, alongside real-world street trials.

## Citation

```bibtex
@inproceedings{walkhazard2027,
  title     = {WalkHazard: A Benchmark for Sidewalk Hazard Reconstruction from Consumer Phone Captures},
  author    = {Yang, Nandi and Liu, Zhizheng and Liu, Liu and Zhou, Bolei},
  year      = {2027}
}
```
