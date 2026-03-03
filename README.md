# Video Watermark Remover

A video watermark removal tool based on deep learning inpainting techniques.

## Features

- Multiple inpainting backends: LaMa, ProPainter, E2FGVI
- Support for both static and dynamic watermarks
- Temporal consistency smoothing
- GPU acceleration support

## Tech Stack

- **Backend**: Python, PyTorch
- **Video Processing**: OpenCV, FFmpeg
- **Models**: LaMa (Large Mask Inpainting), ProPainter
- **Frontend**: TBD (WeChat Mini Program / Douyin Mini Program)

## Installation

```bash
# Clone the repository
git clone <repo-url>
cd video-watermark-remover

# Install dependencies
pip install -r requirements.txt
```

## Usage

```python
from watermark_remover import WatermarkRemover

remover = WatermarkRemover(model="lama")
remover.process_video(
    input_path="input.mp4",
    output_path="output.mp4",
    mask_region=(x, y, width, height)
)
```

## Project Structure

```
.
├── README.md
├── requirements.txt
├── src/
│   ├── models/          # Inpainting models
│   ├── processors/      # Video processing pipelines
│   └── utils/           # Helper functions
└── tests/               # Test cases
```

## License

MIT License
