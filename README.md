# MOSS_analysis_kSA_MOS
Multi-beam Optical Stress Sensor (MOSS) data compiling and analysis for a custom-modiﬁed [kSA MOS](https://k-space.com/product/mos/) system

Designed for the real-time MOSS data (.imm video (raw file) or ASCII (kSA MOS software processed)) from an old (pre-2010s) custom-modiﬁed [kSA MOS](https://k-space.com/product/mos/) system.

### For the ASCII file from the kSA MOS software (`compile_kSA_MOS_ASCII_v2.2.1_ibs.ipynb` pipeline):
- The pipeline is built for compiling the Mean Differential Spacing (MDS) analysis result from the kSA MOS software exported ASCII file.
- The pipeline also plots the stress vs time with annotations.

### For the raw video file (.imm) captured (`Track Laser Dots v2.8.1.2_ibs.ipynb` pipeline):
- The video monitoring the reflection of the laser dot array can be acquired via the kSA MOS software or other software.
- Can be used to do:
1. Convert the video file (.imm file) to a numpy array
2. Define the ROI for detecting/tracking the centroid of the laser dots
3. Detect the laser dots centroid using [K-Means clustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)
4. Track the detected centroid positions
5. Calculate the MDS based on the tracked centroid
6. Plot MDS vs time and stress vs time

## To use:
1. `./analysis/example/` includes the two Jupyter Notebook files as the two analysis/compiling pipelines: `compile_kSA_MOS_ASCII_v2.2.1_ibs.ipynb` and `Track Laser Dots v2.8.1.2_ibs.ipynb`
2. `./analysis/example/Results/` includes the analysis results from the two analysis/compiling pipelines
3. `./analysis/` includes one Jupyter Notebook that includes all the Python functions developed for the two analysis/compiling pipelines: `MOSS_function_v2.7.0.ipynb`
4. `./IBS_DATA/` includes the ASCII data and a screenshot from the kSA MOS software UI as a reference. Both files are linked to the example pipelines given. The video file is absent due to the size limitation. The two analysis/compiling pipelines will fetch the data from this directory to compile and analyze.
