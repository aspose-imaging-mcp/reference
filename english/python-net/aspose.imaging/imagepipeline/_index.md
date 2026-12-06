---
title: ImagePipeline Class
type: docs
weight: 5860
url: /python-net/aspose.imaging/imagepipeline/
---

**Summary:** Represents a deferred image processing pipeline.

**Module:** [aspose.imaging](/imaging/python-net/aspose.imaging/)

**Full Name:** aspose.imaging.ImagePipeline

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [ImagePipeline()](#ImagePipeline__1) | Initializes a new instance of the ImagePipeline class |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| has_pending_changes | bool | r | Gets a value indicating whether this pipeline has pending changes. |
| is_applying | bool | r | Gets a value indicating whether this pipeline is currently applying pending changes. |
| pending_count | int | r | Gets the number of pending changes. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| apply_pending_changes() | Applies all pending changes in the order they were added.<br/>            Applied changes are removed from the pipeline. |
| [blend(target, overlay, mode, origin, overlay_alpha)](#blend_target_overlay_mode_origin_overlay_alpha_1) | Adds a deferred blend operation.<br/>            The whole overlay image is blended over the target image at the specified origin.<br/>            The result is written into the target image. |
| [blend(target, overlay, mode, origin, overlay_area, overlay_alpha)](#blend_target_overlay_mode_origin_overlay_area_overlay_alpha_2) | Adds a deferred blend operation.<br/>            The specified overlay area is blended over the target image at the specified origin.<br/>            The result is written into the target image. |
| [blend(target, overlay, mode, overlay_alpha)](#blend_target_overlay_mode_overlay_alpha_3) | Adds a deferred blend operation.<br/>            The overlay image is blended over the target image at point (0, 0).<br/>            The result is written into the target image. |
| [blend(target, overlay, origin, overlay_alpha)](#blend_target_overlay_origin_overlay_alpha_4) | Adds a deferred normal blend operation.<br/>            The overlay image is blended over the target image at the specified origin.<br/>            The result is written into the target image. |
| clear_pending_changes() | Removes all pending changes without applying them. |


### Constructor: ImagePipeline() {#ImagePipeline__1}


```
 ImagePipeline() 
```

Initializes a new instance of the ImagePipeline class

### Method: blend(target, overlay, mode, origin, overlay_alpha) {#blend_target_overlay_mode_origin_overlay_alpha_1}


```
 blend(target, overlay, mode, origin, overlay_alpha) 
```

Adds a deferred blend operation.<br/>            The whole overlay image is blended over the target image at the specified origin.<br/>            The result is written into the target image.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| target | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The target image to modify. |
| overlay | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The overlay image to blend over the target image. |
| mode | [BlendingMode](/imaging/python-net/aspose.imaging.imagefilters.filteroptions/blendingmode/) | The blend mode. |
| origin | [Point](/imaging/python-net/aspose.imaging/point/) | The target image point where the overlay image will be placed. |
| overlay_alpha | int | The overlay alpha value. |

**Returns**

| Type | Description |
| :- | :- |
| [ImagePipeline](/imaging/python-net/aspose.imaging/imagepipeline/) | This pipeline instance. |


### Method: blend(target, overlay, mode, origin, overlay_area, overlay_alpha) {#blend_target_overlay_mode_origin_overlay_area_overlay_alpha_2}


```
 blend(target, overlay, mode, origin, overlay_area, overlay_alpha) 
```

Adds a deferred blend operation.<br/>            The specified overlay area is blended over the target image at the specified origin.<br/>            The result is written into the target image.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| target | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The target image to modify. |
| overlay | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The overlay image to blend over the target image. |
| mode | [BlendingMode](/imaging/python-net/aspose.imaging.imagefilters.filteroptions/blendingmode/) | The blend mode. |
| origin | [Point](/imaging/python-net/aspose.imaging/point/) | The target image point where the overlay area will be placed. |
| overlay_area | [Rectangle](/imaging/python-net/aspose.imaging/rectangle/) | The overlay image area to use. |
| overlay_alpha | int | The overlay alpha value. |

**Returns**

| Type | Description |
| :- | :- |
| [ImagePipeline](/imaging/python-net/aspose.imaging/imagepipeline/) | This pipeline instance. |


### Method: blend(target, overlay, mode, overlay_alpha) {#blend_target_overlay_mode_overlay_alpha_3}


```
 blend(target, overlay, mode, overlay_alpha) 
```

Adds a deferred blend operation.<br/>            The overlay image is blended over the target image at point (0, 0).<br/>            The result is written into the target image.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| target | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The target image to modify. |
| overlay | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The overlay image to blend over the target image. |
| mode | [BlendingMode](/imaging/python-net/aspose.imaging.imagefilters.filteroptions/blendingmode/) | The blend mode. |
| overlay_alpha | int | The overlay alpha value. |

**Returns**

| Type | Description |
| :- | :- |
| [ImagePipeline](/imaging/python-net/aspose.imaging/imagepipeline/) | This pipeline instance. |


### Method: blend(target, overlay, origin, overlay_alpha) {#blend_target_overlay_origin_overlay_alpha_4}


```
 blend(target, overlay, origin, overlay_alpha) 
```

Adds a deferred normal blend operation.<br/>            The overlay image is blended over the target image at the specified origin.<br/>            The result is written into the target image.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| target | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The target image to modify. |
| overlay | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The overlay image to blend over the target image. |
| origin | [Point](/imaging/python-net/aspose.imaging/point/) | The target image point where the overlay image will be placed. |
| overlay_alpha | int | The overlay alpha value. |

**Returns**

| Type | Description |
| :- | :- |
| [ImagePipeline](/imaging/python-net/aspose.imaging/imagepipeline/) | This pipeline instance. |


