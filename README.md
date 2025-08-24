# Point Cloud Aligner

This Unity project demonstrates 3D point cloud alignment using rigid transformation and RANSAC-based three-point matching.

**🎥 [Project Explanation Video](https://www.youtube.com/watch?v=vq-DcYFiDWs)**

## 📌 Project Description

This application loads and aligns two 3D point cloud files (in .txt format) by computing the rigid transformation matrix (rotation and translation) that best aligns the second point cloud (Q) to the first one (P). It uses a RANSAC-based method to find the best-fit transformation between the point sets, assuming at least 50% of the points are matches.

## 🧠 Features

- Loads two 3D point clouds from text files.
- Aligns the second point cloud to the first using:
  - RANSAC with three-point alignment
  - Rigid transformation assumption: Qi = R·Pi + T
- Displays:
  - Original points (colored per point cloud)
  - Aligned/transformed points
  - Movement lines (before vs after transformation)
- Shows computed rotation matrix and translation vector on the screen.
- Adjustable camera framing to automatically view all relevant points.
- Toggle between view modes via UI button:
  - Colored Point Clouds
  - Movement Lines

## 🗂 File Format

Each point cloud file (.txt) should be in the following format:

```
num_pts
x1 y1 z1
x2 y2 z2
...
xn yn zn
```

- First line: number of 3D points (integer)
- Remaining lines: 3D coordinates as space-separated floats

## 📁 Folder Structure

```
Assets/
├── Resources/
│   ├── pc1.txt
│   └── pc2.txt
├── Scripts/
│   └── SceneManager.cs
...
```

## 🧪 How It Works

- Loads both point clouds from Resources/ folder.
- Applies the RANSAC algorithm to compute the optimal rigid transformation.
- Aligns pc2 to pc1 and visualizes:
  - Aligned points (3rd color)
  - Lines from original to transformed points
- Displays the transformation matrix in the UI.
