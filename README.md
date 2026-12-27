# Anomaly Detection in Sensor Data

An experiment that looks for faults in many sensor and control signals at once, using a neural network that learns what normal behaviour looks like.

## The result

**The model does not work well enough to use yet.** It finds about a quarter of the anomalous time points, and most of its alerts are false.

| Measure | Score | Meaning |
| --- | --- | --- |
| Precision | 0.14 | About 1 in 7 flagged points is a real anomaly |
| Recall | 0.26 | About 1 in 4 anomalous points is found |
| F1 | 0.18 | Precision and recall combined |

The scores are for single time points and are saved in [`reports/metrics.json`](reports/metrics.json). They may be slightly optimistic, because the alert threshold was chosen on test rows that are also part of the final score.

## Why it struggles

The model predicts an upper and a lower limit for each signal and flags values outside them. On normal data, about 90% of values should fall inside those limits. Only 75% did. The model had not learned normal behaviour closely enough, so ordinary readings look like faults.

## How it was done

1. Trained on a period that contains only normal behaviour.
2. Read the data in blocks, so that it fits in memory.
3. Checked the limits on the last part of that normal period.
4. Chose the alert threshold that gave the best F1 on a labelled sample.
5. Scored the remaining data against the known anomalies.

## What to try next

- Train for more than two passes over each block, until about 90% of normal values fall inside the limits.
- Compare with a simple method, such as Isolation Forest, to see whether the neural network is worth its cost.
- Score whole anomaly events as well as single time points.
- Keep the rows used to choose the threshold out of the final score.

## Method and data

- **Method:** RANSynCoders, [published by eBay](https://github.com/eBay/RANSynCoders).
- **Data:** the sensor data is not included in this repository, so the notebook cannot be run from these files alone.

Built by [Saeed Hosseinzadeh](https://github.com/saeedengai)
