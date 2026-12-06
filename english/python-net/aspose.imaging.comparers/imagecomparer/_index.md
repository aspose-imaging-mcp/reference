---
title: ImageComparer Class
type: docs
weight: 50
url: /python-net/aspose.imaging.comparers/imagecomparer/
---

**Summary:** The image comparer.

**Module:** [aspose.imaging.comparers](/imaging/python-net/aspose.imaging.comparers/)

**Full Name:** aspose.imaging.comparers.ImageComparer

## **Methods**
| **Name** | **Description** |
| :- | :- |
| [compare(file_name1, file_name2, comparer_options)](#compare_file_name1_file_name2_comparer_options_1) | Compares two raster images loaded from files using the specified comparer options. |
| [compare(image1, image2, comparer_options)](#compare_image1_image2_comparer_options_2) | Compares two raster images using the specified comparer options. |
| [compare(stream1, stream2, comparer_options)](#compare_stream1_stream2_comparer_options_3) | Compares two raster images loaded from the provided streams using the specified comparer options. |
| [create_difference_mask(file_name1, file_name2)](#create_difference_mask_file_name1_file_name2_4) | Creates a difference mask image by loading images from files. |
| [create_difference_mask(image1, image2)](#create_difference_mask_image1_image2_5) | Creates a difference mask image that highlights pixel differences between two raster images. |
| [create_difference_mask(stream1, stream2)](#create_difference_mask_stream1_stream2_6) | Creates a difference mask image by loading images from binary streams. |


### Method: compare(file_name1, file_name2, comparer_options)  [static] {#compare_file_name1_file_name2_comparer_options_1}


```
 compare(file_name1, file_name2, comparer_options) 
```

Compares two raster images loaded from files using the specified comparer options.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| file_name1 | string | The full path to the first file to compare. |
| file_name2 | string | The full path to the second file to compare. |
| comparer_options | [IImageComparerOptions](/imaging/python-net/aspose.imaging.comparers.options/iimagecompareroptions/) | The options that control the comparison algorithm. |

**Returns**

| Type | Description |
| :- | :- |
| [IImageComparerResult](/imaging/python-net/aspose.imaging.comparers/iimagecomparerresult/) | The comparison result. PSNR returns [PsnrComparerResult](/imaging/python-net/aspose.imaging.comparers/psnrcomparerresult/); others expose similarity 0-100. |


### Method: compare(image1, image2, comparer_options)  [static] {#compare_image1_image2_comparer_options_2}


```
 compare(image1, image2, comparer_options) 
```

Compares two raster images using the specified comparer options.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| image1 | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The first raster image to compare. |
| image2 | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The second raster image to compare. |
| comparer_options | [IImageComparerOptions](/imaging/python-net/aspose.imaging.comparers.options/iimagecompareroptions/) | The options that control the comparison algorithm. |

**Returns**

| Type | Description |
| :- | :- |
| [IImageComparerResult](/imaging/python-net/aspose.imaging.comparers/iimagecomparerresult/) | The comparison result. PSNR returns [PsnrComparerResult](/imaging/python-net/aspose.imaging.comparers/psnrcomparerresult/); others expose similarity 0-100. |


### Method: compare(stream1, stream2, comparer_options)  [static] {#compare_stream1_stream2_comparer_options_3}


```
 compare(stream1, stream2, comparer_options) 
```

Compares two raster images loaded from the provided streams using the specified comparer options.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| stream1 | _io.BufferedRandom | The first stream to compare. For decoded comparers the stream must contain valid image data. |
| stream2 | _io.BufferedRandom | The second stream to compare. For decoded comparers the stream must contain valid image data. |
| comparer_options | [IImageComparerOptions](/imaging/python-net/aspose.imaging.comparers.options/iimagecompareroptions/) | The options that control the comparison algorithm. |

**Returns**

| Type | Description |
| :- | :- |
| [IImageComparerResult](/imaging/python-net/aspose.imaging.comparers/iimagecomparerresult/) | The comparison result. PSNR returns [PsnrComparerResult](/imaging/python-net/aspose.imaging.comparers/psnrcomparerresult/); others expose similarity 0-100. |


### Method: create_difference_mask(file_name1, file_name2)  [static] {#create_difference_mask_file_name1_file_name2_4}


```
 create_difference_mask(file_name1, file_name2) 
```

Creates a difference mask image by loading images from files.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| file_name1 | string | The full path to the first image file. The file must exist and contain valid image data. |
| file_name2 | string | The full path to the second image file. The file must exist and contain valid image data. |

**Returns**

| Type | Description |
| :- | :- |
| [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | A new [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) representing the difference mask, highlighting pixel differences between the two images loaded from files. |


### Method: create_difference_mask(image1, image2)  [static] {#create_difference_mask_image1_image2_5}


```
 create_difference_mask(image1, image2) 
```

Creates a difference mask image that highlights pixel differences between two raster images.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| image1 | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The first raster image to compare. Must have the same dimensions as the second image. |
| image2 | [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | The second raster image to compare. Must have the same dimensions as the first image. |

**Returns**

| Type | Description |
| :- | :- |
| [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | A new [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) representing the difference mask. In the resulting image,<br/>            pixels where the two input images differ are highlighted, typically in red or another contrasting color,<br/>            while matching pixels are rendered in black or neutral tones. |


### Method: create_difference_mask(stream1, stream2)  [static] {#create_difference_mask_stream1_stream2_6}


```
 create_difference_mask(stream1, stream2) 
```

Creates a difference mask image by loading images from binary streams.

**Parameters:**

| Parameter | Type | Description |
| :- | :- | :- |
| stream1 | _io.BufferedRandom | The first stream containing image data. Must be readable and contain valid image data. |
| stream2 | _io.BufferedRandom | The second stream containing image data. Must be readable and contain valid image data. |

**Returns**

| Type | Description |
| :- | :- |
| [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) | A new [RasterImage](/imaging/python-net/aspose.imaging/rasterimage/) representing the difference mask, highlighting pixel differences between the two loaded images. |


