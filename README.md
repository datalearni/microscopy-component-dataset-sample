# Microscopy Component Dataset — Anonymous Preview

This repository is an anonymized preview subset of a microscopy image dataset with
**16 annotated component classes**. It is shared for anonymous review and
demonstration only. Author identities, institutions, machine paths, and original
file names are not included in the published files.

## At a glance

- **32 RGB microscopy images**, all **960 × 540**, selected from the validation split
- **16 classes**, **2 images per class**
- **One annotated component per image**
- **YOLO** bounding-box labels, **COCO** bounding boxes, and **LabelMe** polygons
- Lightweight preview: the full dataset is not included

![Overview of the 32 samples](preview/overview.jpg)

The overview shows the anonymized sample IDs, class names, and bounding boxes.
Full-resolution images and annotation files are provided below.

## Repository contents

| Path | Description |
| --- | --- |
| `images/` | 32 JPEG images named `sample_01.jpg` … `sample_32.jpg` |
| `labels/` | YOLO-format labels `sample_01.txt` … `sample_32.txt` |
| `annotations/instances_sample.json` | COCO-format bounding boxes for the 32 samples |
| `annotations/labelme/` | LabelMe polygon annotations with embedded image data removed |
| `preview/overview.jpg` | Contact sheet shown above |
| `classes.txt` | Class names in class-ID order (one per line) |
| `data.yaml` | Minimal YOLO configuration with relative paths |
| `sample_manifest.csv` | Per-sample metadata: class, image, label, and bounding box |

All paths in the repository are relative. There are no absolute paths in the
configuration files, annotation files, or README.

## Classes

Class IDs are zero-based and match the YOLO label indices and the COCO
`category_id` values.

| ID | Class name | Preview samples |
| ---: | --- | --- |
| 0 | `BS_Fibres` | sample_01, sample_02 |
| 1 | `CH_oilpipeline` | sample_03, sample_04 |
| 2 | `DH_Needlesofcalciumoxalate` | sample_05, sample_06 |
| 3 | `DS_ConjoinedLactiferousDuct` | sample_07, sample_08 |
| 4 | `GZ_squareshapedsclereid` | sample_09, sample_10 |
| 5 | `JHP_branchedsclereid` | sample_11, sample_12 |
| 6 | `HQ_Phloemfibres` | sample_13, sample_14 |
| 7 | `JBX_acicularcal` | sample_15, sample_16 |
| 8 | `QL_rounde` | sample_17, sample_18 |
| 9 | `QM_calcium` | sample_19, sample_20 |
| 10 | `SFC_fragmen` | sample_21, sample_22 |
| 11 | `SG_prismaticcal` | sample_23, sample_24 |
| 12 | `SW_stellatehair` | sample_25, sample_26 |
| 13 | `TBC_rounded` | sample_27, sample_28 |
| 14 | `TBC_seta` | sample_29, sample_30 |
| 15 | `TR_conch` | sample_31, sample_32 |

The class names are the original abbreviated codes used by the dataset; they are
kept as-is so that the preview can be compared with the source annotations.

## Annotation formats

### YOLO labels

Each line has the form:

```
<class_id> <x_center> <y_center> <width> <height>
```

Coordinates are normalized to `[0, 1]` by image width and height. Example
(`sample_01.txt`):

```
0 0.389062 0.505556 0.623958 0.966667
```

The preview `data.yaml` declares a single validation split over the 32 images and
is intended for inspection, inference, and detection validation—not as a benchmark
training set.

### COCO annotations

`annotations/instances_sample.json` contains `images`, `annotations`, and
`categories`. Each image has one annotation:

- `bbox` is `[x, y, width, height]` in pixel coordinates
- `area` is the source bounding-box area
- `category_id` is the zero-based class ID
- `file_name` is relative to the repository root (for example, `images/sample_01.jpg`)

Only bounding boxes are included in the COCO preview. Polygon geometry is kept in
the LabelMe files.

### LabelMe polygons

`annotations/labelme/sample_XX.json` preserves the polygon `shapes`, class labels,
image dimensions, and labeler-independent metadata. The embedded `imageData`
payload was removed to keep the repository small; `imagePath` points to the
corresponding image with a relative path (`../../images/sample_XX.jpg`).

## Usage examples

```python
import json
from PIL import Image

data = json.load(open("annotations/instances_sample.json", encoding="utf-8"))
for image in data["images"][:3]:
    im = Image.open(image["file_name"])
    print(image["id"], image["file_name"], im.size)
```

YOLO label for `sample_01.jpg`:

```python
label_path = "labels/sample_01.txt"
cls, cx, cy, w, h = map(float, open(label_path).read().split())
print(cls, cx, cy, w, h)
```

## Anonymization notes

- Images were renamed to neutral IDs; source file names are not published.
- No EXIF/XMP/ICC metadata was found in the source JPEGs, and the published JPEGs
  retain only their minimal JPEG (JFIF) headers.
- The source absolute paths in the YOLO configuration were replaced with new,
  relative configuration files.
- LabelMe `imageData` (base64 image payload) and the source `imagePath` were removed.
- No author, institution, local user, URL, email, or machine path is present in the
  published files.
- Class IDs and annotation geometries were not altered. `data.yaml`, `classes.txt`,
  and `sample_manifest.csv` were generated for this preview.

## Licensing and use

No license is granted by this repository. The preview is provided solely for
anonymous review and evaluation, and it is not a grant of reuse rights. All rights
remain with the dataset owner; please contact the authors for any other use.
