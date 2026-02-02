# Segment Extraction Pipeline

This page describes the LSTM segment extraction pipeline for preprocessing IMU gait data and extracting straight-line walking segments.

## Overview

The pipeline consists of two main steps:
1. **Preprocessing**: Correct heading drift and Y-axis drift while preserving gait features
2. **Segment Extraction**: Extract straight-line walking segments using threshold-based detection

![Pipeline Flowchart](https://raw.githubusercontent.com/Taiyou/gait-skeleton-visualization/main/docs/images/pipeline_flowchart.png)

## Quick Start

```python
from scripts.gait_analysis import extract_segments_from_file

# Extract segments from a file
segments, info = extract_segments_from_file("path/to/data.xlsx")

print(f"Extracted {len(segments)} segments")
print(f"Straight walking ratio: {info['straight_ratio']*100:.1f}%")
```

## Installation

No additional installation required. The module is part of the gait-skeleton-visualization package.

---

## Preprocessing

### Before vs After

The preprocessing step corrects Y-axis drift caused by IMU heading errors while preserving the gait rhythm:

![Preprocessing Comparison](https://raw.githubusercontent.com/Taiyou/gait-skeleton-visualization/main/docs/images/preprocessing_comparison.png)

**Key effects:**
- Y-axis range reduced from ~5m to ~0.04m (>90% reduction)
- Forward movement (X-axis) preserved
- Gait oscillation patterns preserved

### Drift Correction Strength

| Strength | Cutoff Frequency | Use Case |
|----------|-----------------|----------|
| minimal | 0.05 Hz | Preserve more features |
| **moderate** | **0.1 Hz** | **Recommended** |
| aggressive | 0.2 Hz | Maximum drift removal |

---

## Segment Extraction Process

The extraction process identifies straight-line walking segments through velocity and heading analysis:

![Segment Extraction Demo](https://raw.githubusercontent.com/Taiyou/gait-skeleton-visualization/main/docs/images/segment_extraction_demo.png)

**Step-by-step:**
1. **Velocity Thresholding**: Identify frames where velocity > 0.4 m/s (walking)
2. **Heading Change Detection**: Exclude frames where direction changes rapidly (turns)
3. **Segment Extraction**: Extract continuous straight-walking regions

---

## Overlapping Windows

To increase training data for LSTM, long segments are split into overlapping windows:

![Overlapping Windows](https://raw.githubusercontent.com/Taiyou/gait-skeleton-visualization/main/docs/images/overlapping_windows.png)

**Configuration:**
- Window size: 5 seconds (300 frames at 60 Hz)
- Overlap: 50% (2.5 seconds)
- Result: 1 segment of 15s → 5 training samples

---

## Experiment Results

We compared multiple extraction methods on 30 subjects:

![Experiment Results](https://raw.githubusercontent.com/Taiyou/gait-skeleton-visualization/main/docs/images/experiment_results.png)

| Method | Total Segments | Best for N Subjects |
|--------|---------------|---------------------|
| **Threshold + Preprocessing** | **1,081** | **27** |
| Threshold + Raw | 820 | 6 |
| Spike v1 + Preprocessing | 1,029 | 1 |
| Spike v2 + Raw | 309 | 2 |

**Conclusion**: Threshold-based detection with preprocessing provides the best and most stable results.

---

## API Reference

### High-Level Functions

#### `extract_segments_from_file(file_path, config=None)`

Extract segments from an Excel file.

**Parameters:**
- `file_path`: Path to Excel file with Xsens data
- `config`: Optional `SegmentExtractionConfig` object

**Returns:**
- `segments`: List of `ExtractedSegment` objects
- `info`: Dictionary with extraction statistics

#### `extract_segments_from_data(data, config=None)`

Extract segments from a numpy array.

**Parameters:**
- `data`: Position data array `(n_frames, n_joints, 3)`
- `config`: Optional `SegmentExtractionConfig` object

#### `batch_extract_segments(file_paths, config=None)`

Process multiple files in batch.

**Parameters:**
- `file_paths`: List of file paths
- `config`: Optional `SegmentExtractionConfig` object

### Configuration

```python
from scripts.gait_analysis import SegmentExtractionConfig

config = SegmentExtractionConfig(
    # Frame rate
    frame_rate=60,

    # Preprocessing
    use_preprocessing=True,
    drift_correction_strength='moderate',  # 'minimal', 'moderate', 'aggressive'

    # Segment extraction
    velocity_threshold=0.4,           # m/s
    heading_change_threshold=0.1,     # rad/frame (~5.7 degrees)
    min_segment_meters=5.0,           # minimum segment distance
    min_segment_seconds=2.0,          # minimum segment duration

    # Overlapping windows for LSTM
    use_overlapping_windows=True,
    window_seconds=5.0,               # window size
    window_overlap=0.5,               # 50% overlap
)
```

### ExtractedSegment

Each extracted segment contains:

```python
segment.data           # (n_frames, n_joints, 3) position data
segment.start_frame    # start frame index
segment.end_frame      # end frame index
segment.duration_sec   # duration in seconds
segment.distance_m     # distance traveled in meters
segment.mean_velocity  # average velocity in m/s
segment.is_window      # True if from overlapping window
```

---

## Example: Full Pipeline

```python
from scripts.gait_analysis import (
    extract_segments_from_file,
    get_segments_as_array,
    SegmentExtractionConfig,
)
import numpy as np

# Configure
config = SegmentExtractionConfig(
    min_segment_meters=7.0,
    window_seconds=5.0,
)

# Extract
segments, info = extract_segments_from_file("data.xlsx", config=config)

print(f"Extracted {len(segments)} segments")
print(f"Total frames: {info['total_segment_frames']}")

# Convert to array for LSTM
X = get_segments_as_array(segments, pad_to_length=300)
print(f"Array shape: {X.shape}")  # (n_segments, 300, 23, 3)

# Use pelvis position only
X_pelvis = X[:, :, 0, :2]  # (n_segments, 300, 2) - X, Y positions
```

---

## Troubleshooting

### No segments extracted

- Check if velocity threshold is appropriate for your data
- Try lowering `min_segment_meters`
- Verify data is not stationary

### Too few segments

- Lower `heading_change_threshold` (allows more direction variation)
- Reduce `min_segment_meters`
- Enable overlapping windows

### Preprocessing produces unexpected results

- Try `drift_correction_strength='minimal'`
- Some data with low drift may work better without preprocessing

---

## See Also

- [[Smooth PCA]] - Detailed explanation of heading correction
- [[Noise Removal]] - Overview of noise removal techniques
- [[Python API]] - General Python API reference
