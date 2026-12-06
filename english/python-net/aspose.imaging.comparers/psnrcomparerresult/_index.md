---
title: PsnrComparerResult Class
type: docs
weight: 80
url: /python-net/aspose.imaging.comparers/psnrcomparerresult/
---

**Summary:** Peak Signal-to-Noise Ration comparer result.

**Module:** [aspose.imaging.comparers](/imaging/python-net/aspose.imaging.comparers/)

**Full Name:** aspose.imaging.comparers.PsnrComparerResult

**Inheritance:** IImageComparerResult

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| decibels | float | r | Gets the Peak Signal-to-Noise Ration in decibels. |
| similarity_percent | float | r | Gets the similarity in the range 0-100 from [PsnrComparerResult.decibels](/imaging/python-net/aspose.imaging.comparers/psnrcomparerresult/) as<br/>            <c>100 * (1 - 10^(-Decibels / 20))</c>.<br/>            +∞ is 100. Non-positive dB, including −∞, and NaN are 0. |


