# RaCo-SLAM: A Physics-Informed  4D Radar SLAM with Co-visibility Consistency Factor

<div align="justify">

Robust all-weather localization is a critical capability for autonomous systems. While 4D mmWave radar offers superior resilience to adverse environmental conditions compared to LiDAR and cameras, its application in high-precision SLAM is hindered by significant challenges, including severe point cloud sparsity, complex noise characteristics, and the prevalence of dynamic objects. To address these issues, we propose **RaCo-SLAM**, a robust and real-time 4D mmWave radar SLAM framework with co-visibility consistency. This framework features a novel **physics-informed probabilistic model** for adaptive feature extraction from sparse and noisy point clouds. For global consistency, we introduce a **co-visibility consistency factor** into the global optimization, moving beyond conventional loop-closure methods. This factor directly minimizes point-to-point registration errors to enforce global consistency and is designed for parallel real-time execution on a standard CPU. Comprehensive evaluation on diverse and challenging real-world datasets demonstrates state-of-the-art accuracy and robustness, achieving real-time performance exceeding **40 Hz** on a standard CPU.

</div>


##  0\. System architecture

![alt text](fig/system.png)


<div align="justify">

The system transforms sparse, noisy radar scans into a globally consistent map and trajectory via three main modules: (1) a point cloud preprocessing stage for ego-velocity estimation and probabilistic feature extraction, (2) a scan-to-map registration module for local motion estimation, and (3) a global optimization module, where a factor graph leverages our novel co-visibility consistency factors to ensure global consistency.

</div>


## 1\. Dependency

### 1.1 **RaCo-SLAM** requires the following libraries:

  - Ubuntu >= 18.04. And Ubuntu 20.04 is recommended.
  - A C++17 compiler (GCC or Clang)
  - CMake 3.10 or higher
  - [GTSAM](https://gtsam.org/)
  - [PCL](https://pointclouds.org/)
  - [Intel Threading Building Blocks (TBB)](https://github.com/oneapi-src/oneTBB) for parallelization

## 2\. Install

Use the following commands to download and compile the package.

```sh
git clone https://github.com/anonymous4open/racoslam.git
cd ..
catkin_make
```


## 3\. Run
```bash
source devel/setup.bash
roslaunch raco_slam <your launch file name>.launch

rosbay play <your rosbag>
```


## 4\. Public dataset

- **MSC dataset**: [page](https://mscrad4r.github.io/home/)
- **NTU dataset**: [github](https://github.com/junzhang2016/NTU4DRadLM) 
- **HeRCULES Dataset**: [page](https://sites.google.com/view/herculesdataset)
