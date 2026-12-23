# Chest X-ray classification with CNNs

Tests whether image preprocessing helps four CNN architectures recognise lung conditions on chest X-rays. Team course project; this is research code, not a medical device.

## Method

1. **Preprocess:** remove the background, noise and diaphragm, then enhance contrast.
2. **Train:** fine-tune DenseNet121, VGG19, EfficientNetV2 and ConvNeXt on 40,000 weighted random samples.
3. **Evaluate:** AUC on ChestX-ray14 and CheXpert.

## Results

Mean AUC (%) from Table 2 of [the report](Report.pdf):

| Model | ChestX-ray14, raw | ChestX-ray14, preprocessed | CheXpert, raw | CheXpert, preprocessed |
| --- | ---: | ---: | ---: | ---: |
| DenseNet121 | 49 | 55 | 65.16 | 68.39 |
| VGG19 | 62.91 | 64.50 | 63.59 | 60.98 |
| EfficientNetV2 | 68.81 | 69.21 | 66.45 | 68.64 |
| **ConvNeXt** | 75.60 | **77.22** | 68.21 | **73.84** |

Preprocessing raised AUC in seven of eight comparisons; VGG19 on CheXpert got worse. ConvNeXt was best on both datasets. Cardiomegaly was the easiest label (AUC 0.87 and 0.86) and pneumonia was hard (0.61 and 0.66).

## Limitations

- About 20% of the available images were used, and the report gives no repeated runs, so small differences may be noise.
- The images are not included. Request ChestX-ray14 from the NIH Clinical Center and CheXpert from the Stanford ML Group.

## Files

[`source_code.ipynb`](source_code.ipynb) holds preprocessing, training and evaluation. [`Report.pdf`](Report.pdf) is the full report in Vietnamese.

## Authors

Quy Hoang Nguyen, Van Truong-Minh Nguyen, Khanh Phuoc-Bao Truong, Tien Minh Nguyen. University of Information Technology, VNU-HCM.
