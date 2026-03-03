# OccupancyMap

**OccupancyMap** is a high-performance computer vision pipeline designed to transform standard video sequences into interactive, navigable 2D occupancy grids. By leveraging state-of-the-art depth estimation and visual geometry models, it reconstructs 3D environments and facilitates intelligent path planning for autonomous systems or interactive visualizations.

## 🚀 Key Features

*   **Advanced Depth Estimation**: Integrates [Depth-Anything-3](Depth-Anything-3/README.md) (DA3) and [VGGT](vggt/README.md) (Visual Geometry Grounded Transformer) for robust, spatially consistent depth and pose estimation.
*   **3D-to-2D Mapping**: Automatically extracts clean ground planes and ceilings from dense 3D point clouds to generate high-fidelity 2D "top-down" maps.
*   **Interactive Navigation**: Features a dynamic path planner ([navigate.py](navigate.py)) using A* to calculate routes from the current camera position to user-defined targets.
*   **Modular Pipelines**:
    *   **Standard Extraction**: [video_to_occupancy.py](video_to_occupancy.py) (DA3-powered).
    *   **Geometric Extraction**: [video_to_occupancy_vggt.py](video_to_occupancy_vggt.py) (VGGT-powered for multi-view geometry).
    *   **Animated Visuals**: [video_to_occupancy_anim.py](video_to_occupancy_anim.py) for generating temporal occupancy visualizations.

## 🛠️ Installation

### Prerequisites
- Python 3.10+
- CUDA-compatible GPU (Highly Recommended)

### Setup
1. **Clone the Repository** (with submodules):
   ```bash
   git clone --recursive https://github.com/your-repo/OccupancyMap.git
   cd OccupancyMap
   ```

2. **Install Dependencies**:
   It is recommended to use a virtual environment.
   ```bash
   pip install -r Depth-Anything-3/requirements.txt
   pip install -r vggt/requirements.txt
   # Additional system requirements (e.g., Open3D, PyColmap) may be needed depending on OS.
   ```

## 📖 Usage

### 1. Generate Occupancy Data
Process a video to estimate depth, poses, and generate the primary occupancy grid metadata.

```bash
# Using Depth-Anything-3
python video_to_occupancy.py --video path/to/your_video.mp4 --output map_data.npz
```

### 2. Navigate and Path Plan
Load the generated `.npz` file to interactively plan paths within the environment.

```bash
python navigate.py --data map_data.npz
```

**Controls**:
- **Click & Drag**: Draw a bounding box around your target destination in the video frame.
- **Enter**: Calculate and display the A* path from the current camera position to the target on the occupancy grid.

## 🏗️ Architecture

1.  **Ingestion**: Standard video input (mp4, avi).
2.  **Depth/Pose Estimation**: DA3 or VGGT processes frames to get per-pixel depth and relative camera motion.
3.  **Point Cloud Fusion**: Back-projects frames into a global 3D coordinate system.
4.  **Grid Projection**: Detects the floor plane, filters noise, and projects points to a 2D grid.
5.  **Navigation**: Users interact with the frames to set goals, and the system resolves coordinates back to the occupancy grid for navigation.

## 🤝 Acknowledgments

This project utilizes several state-of-the-art models:
- [Depth-Anything-3](https://github.com/DepthAnything/Depth-Anything-V2) (integrated as `Depth-Anything-3`)
- [VGGT](https://github.com/vggt-org/vggt) (integrated as `vggt`)
- [Open3D](http://www.open3d.org/) for point cloud processing.
