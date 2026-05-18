# RG-IVD: Region-Guided Intersection Vehicle Detection Dataset

RG-IVD is a large-scale traffic surveillance dataset captured from fixed-viewpoint cameras at urban road intersections. The dataset is designed for region-guided vehicle detection research, covering 15 representative intersection scenarios grouped into four scene categories across 6,614 annotated frames.

## Dataset Demo Link
链接: https://pan.baidu.com/s/10RxFqut3jRzfqx_LjSML-A?pwd=nsa7 提取码: nsa7 


## Dataset Overview

| Property | Value |
|----------|-------|
| Total frames | 6,614 |
| Vehicle categories | Bus, Car, Truck |
| Annotation format | YOLO (normalized bounding boxes) |
| Resolution | 1920×1080 |
| Scene categories | 4 (Night, Rainy, Daytime, Sunny) |

## Scene Breakdown

| Category | Frames | Description |
|----------|--------|-------------|
| Night | 434 | Low illumination, no street lighting |
| Rainy | 450 | Rainy weather at overpass intersection, reduced visibility |
| Daytime | 435 | Dusk, low-angle backlit conditions |
| Sunny | 5,295 | Normal daylight across various intersection layouts including dual left-turn, overpass, straight-left-right, free-flow, construction, and right-turn dedicated lanes |

## Download

A demonstration subset including sample images, annotations, and data split protocol is available in this repository. The complete dataset will be released upon publication of the associated paper.

## Data Split

- **Train**: `SY_train.txt`
- **Test**: `SY_test.txt`

## Annotation Protocol

Each frame is annotated with axis-aligned bounding boxes in YOLO format:

```
<class_id> <cx> <cy> <width> <height>
```

Class IDs: `0` = Bus, `1` = Car, `2` = Truck. All coordinates are normalized to `[0, 1]` relative to frame width and height.

## Citation

If you use RG-IVD in your research, please cite the associated paper.

## License

The dataset is released for academic research use only. Commercial use is prohibited. Usage must comply with local traffic surveillance regulations.
