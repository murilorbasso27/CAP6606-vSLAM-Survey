
# Reference Index — Visual SLAM Survey

This page lists the 20 research papers used in my CAP 6606 survey, organized into three categories. Complete citation information is available in [references.bib](references.bib).

## 1. Traditional SLAM and Visual Odometry (5 Papers)

1. **ORB-SLAM2 (2017)** — [Mur-Artal & Tardós](https://doi.org/10.1109/TRO.2017.2705103). Feature-based SLAM with loop closure and relocalization.

2. **ORB-SLAM3 (2021)** — [Campos et al.](https://doi.org/10.1109/TRO.2021.3075644). Extends visual SLAM with inertial sensing and multiple maps.

3. **DSO (2018)** — [Engel et al.](https://doi.org/10.1109/TPAMI.2017.2658577). Direct visual odometry using image intensity information.

4. **LSD-SLAM (2014)** — [Engel et al.](https://doi.org/10.1007/978-3-319-10605-2_54). Direct monocular SLAM with semi-dense mapping.

5. **RTAB-Map (2019)** — [Labbé & Michaud](https://doi.org/10.1002/rob.21831). Long-term mapping with loop closure and graph optimization.

## 2. Learning-Based Methods (5 Papers)

1. **DeepFactors (2020)** — [Czarnowski et al.](https://doi.org/10.1109/LRA.2020.2965415). Combines learned depth representations with geometric optimization.

2. **DROID-SLAM (2021)** — [Teed & Deng](https://proceedings.neurips.cc/paper_files/paper/2021/hash/89fcd07f20b6785b92134bd6c1d0fa42-Abstract.html). Uses deep learning and iterative optimization for visual SLAM.

3. **DPVO (2023)** — [Teed et al.](https://papers.neurips.cc/paper_files/paper/2023/hash/7ac484b0f1a1719ad5be9aa8c8455fbb-Abstract-Conference.html). Learning-based visual odometry focused on efficiency.

4. **MASt3R-SLAM (2025)** — [Murai et al.](https://openaccess.thecvf.com/content/CVPR2025/html/Murai_MASt3R-SLAM_Real-Time_Dense_SLAM_with_3D_Reconstruction_Priors_CVPR_2025_paper.html). Dense SLAM using pretrained 3D reconstruction priors.

5. **SLAM3R (2025)** — [Liu et al.](https://openaccess.thecvf.com/content/CVPR2025/html/Liu_SLAM3R_Real-Time_Dense_Scene_Reconstruction_from_Monocular_RGB_Videos_CVPR_2025_paper.html). Learning-based dense reconstruction from monocular video.

## 3. Datasets and Evaluation (10 Papers)

1. **TUM RGB-D (2012)** — [Sturm et al.](https://doi.org/10.1109/IROS.2012.6385773). RGB-D benchmark for evaluating trajectory accuracy.

2. **KITTI (2013)** — [Geiger et al.](https://doi.org/10.1177/0278364913491297). Outdoor driving and visual odometry benchmark.

3. **EuRoC MAV (2016)** — [Burri et al.](https://doi.org/10.1177/0278364915620033). Stereo-inertial dataset with challenging motion.

4. **Oxford RobotCar (2017)** — [Maddern et al.](https://doi.org/10.1177/0278364916679498). Repeated routes under different weather and lighting conditions.

5. **NCLT (2016)** — [Carlevaris-Bianco et al.](https://doi.org/10.1177/0278364915614638). Long-term localization across changing environments.

6. **Newer College (2020)** — [Ramezani et al.](https://doi.org/10.1109/IROS45743.2020.9340849). LiDAR, vision, and inertial dataset with ground truth.

7. **UrbanLoco (2020)** — [Wen et al.](https://doi.org/10.1109/ICRA40945.2020.9196526). Multi-sensor dataset collected in urban environments.

8. **M2DGR (2022)** — [Yin et al.](https://doi.org/10.1109/LRA.2021.3138527). Multi-sensor dataset for ground-robot SLAM.

9. **Boreas (2023)** — [Burnett et al.](https://doi.org/10.1177/02783649231160195). Autonomous driving dataset covering different seasons and weather conditions.

10. **M3DGR (2025)** — [Zhang et al.](https://arxiv.org/abs/2507.08364). Multi-sensor benchmark focused on challenging conditions (arXiv preprint).

## Notes

The survey compares accuracy, robustness, computational requirements, and evaluation methods. Some approaches focus on visual odometry or 3D reconstruction rather than complete SLAM systems.

All performance results discussed in the paper come from published research. This repository provides citation information and links to the original publications, but does not include copyrighted PDFs.
