# Annotation document format — v1

This folder is the **single source of truth** for how annotations are stored, exchanged and exported. Frontend (`frontend/src/core`) and backend (`backend/app/schemas`) both load `annotation-document.v1.schema.json` from here and both implement the structural invariants below. Changing anything in this folder requires an ADR, a `schemaVersion` bump and a migration function (root `AGENTS.md` INV-3).

## 1. Coordinate convention

- Coordinates are **floats in image pixel space** of the **displayed image**: if the uploaded file had an EXIF orientation other than 1, the displayed image is the orientation-corrected one (see `backend/AGENTS.md` B6).
- The origin `(0, 0)` is the **top-left corner of the top-left pixel**. The x axis points right, the y axis points down. Pixel `(i, j)` covers the square `[i, i+1) × [j, j+1)`; its center is `(i + 0.5, j + 0.5)`.
- The image rectangle is `[0, width] × [0, height]`. This is the same convention COCO uses for `bbox` and `segmentation`.
- Values are never rounded on save. Exports keep full precision unless the target format requires integers.
- `rotation` is in degrees, normalized to `[0, 360)`, clockwise on screen, around the shape **center**:
  - rect center = `(x + width/2, y + height/2)`; `x, y` is the top-left of the **unrotated** rectangle;
  - ellipse center = `(cx, cy)`.
  - Day-1 UI never creates rotation ≠ 0, but every consumer must handle it.
- A circle is its own kind (`circle`), not an ellipse with equal radii, so exports can treat it explicitly.

## 2. Tree model

- `nodes` holds every group and region, keyed by ID.
- `rootOrder` lists the top-level nodes; a group's `children` lists its direct children. In both lists, **later entries are drawn on top** (z-order).
- Groups may nest to any depth. Groups may carry a label, a name, notes and attributes, exactly like regions.
- `visible: false` and `locked: false/true` are stored per node. Effective visibility/lock of a node is the AND/OR with its ancestors (a hidden group hides all descendants; a locked group locks all descendants); the stored flags are not rewritten when an ancestor changes.

## 3. Structural invariants (mandatory, checked by both sides)

| ID | Rule |
|---|---|
| S-1 | For every entry in `nodes`, the key equals `node.id`. |
| S-2 | Every node appears **exactly once** in exactly one ordering list: in `rootOrder` if `parentId` is `null`, otherwise in the `children` of the group whose ID equals its `parentId`. |
| S-3 | Every ID in `rootOrder` and in any `children` refers to an existing node. |
| S-4 | `parentId`, when not null, refers to an existing node of `type: "group"`. |
| S-5 | The parent relation has no cycles. |
| S-6 | Every non-null `labelId` refers to a label class of the image's project (checked by the backend; archived classes are allowed). |
| S-7 | All numbers are finite. Clients clamp newly drawn and edited geometry to the image rectangle; the backend accepts any finite value and does not reject out-of-bounds geometry, so imported or legacy annotations are never refused. |
| S-8 | Size limits: at most 20,000 nodes, at most 100,000 points per shape, serialized payload at most 5 MB. |

## 4. Minimal valid document

```json
{
  "schemaVersion": 1,
  "imageId": "0193b3f0-6c1e-7a52-9d4e-2f8b1c0a9e11",
  "rootOrder": [],
  "nodes": {}
}
```

## 5. Example with a group

```json
{
  "schemaVersion": 1,
  "imageId": "0193b3f0-6c1e-7a52-9d4e-2f8b1c0a9e11",
  "rootOrder": ["g1", "r3"],
  "nodes": {
    "g1": { "id": "g1", "type": "group", "parentId": null, "children": ["r1", "r2"],
            "name": "Person A", "labelId": "lbl-person", "attributes": {}, "notes": "",
            "visible": true, "locked": false },
    "r1": { "id": "r1", "type": "region", "parentId": "g1",
            "geometry": { "kind": "rect", "x": 120.5, "y": 88, "width": 64, "height": 70.25, "rotation": 0 },
            "name": "head", "labelId": "lbl-head", "attributes": {}, "notes": "",
            "visible": true, "locked": false },
    "r2": { "id": "r2", "type": "region", "parentId": "g1",
            "geometry": { "kind": "polygon", "points": [[130, 160], [190, 162], [185, 300], [128, 298]] },
            "name": "torso", "labelId": "lbl-torso", "attributes": {}, "notes": "",
            "visible": true, "locked": false },
    "r3": { "id": "r3", "type": "region", "parentId": null,
            "geometry": { "kind": "circle", "cx": 400, "cy": 210, "r": 18.5 },
            "name": "", "labelId": null, "attributes": {}, "notes": "",
            "visible": true, "locked": false }
  }
}
```

Both examples are kept as test fixtures in `examples/` and must validate in frontend and backend tests.

## 6. Export mapping (summary; details in work order WO-B3)

| Kind | Native JSON | COCO |
|---|---|---|
| rect (rotation 0) | as stored | `bbox` = `[x, y, width, height]`; `segmentation` = 4 corners |
| rect (rotation ≠ 0) | as stored | `segmentation` = 4 rotated corners; `bbox` = bounding box of corners |
| circle, ellipse | as stored | `segmentation` = 64-vertex polygon; `bbox` = bounding box of polygon |
| polygon | as stored | `segmentation` = flattened points; `bbox` = bounding box |
| polyline, point | as stored | not exported as COCO annotations; counted in `info.annotator.skipped` |
| unlabeled region | as stored | not exported; counted in `info.annotator.skipped` |
| groups | as stored | flattened; each annotation carries `annotator.groupPath` (list of ancestor group IDs and names) |
