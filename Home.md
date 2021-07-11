Welcome to the movie_fMRI_analysis wiki!

Here I'll briefly describe what our team (4 people people) has done in the past semester (from Feb-June 2021), with the final ppt here, and report here. As described in the intro part, this is our first systematic attempt to implement the [NI2020 paper](https://www.sciencedirect.com/science/article/pii/S1053811920301749) using the [Naturalistic Neuroimaging Database](https://openneuro.org/datasets/ds002837/versions/1.0.6). To do so, we first have to download the data, read the paper, and then understand the concepts, and then try our procedures to implement it, and then apply to several other movies.

The processes can be summarized as:
1). fMRI data preprocessing
2). create 1000-unit (or 1050-volume nii files for later analysis)
3). create 17-network ROI masks
4). create inter-subject similarity (ISS) measures..
5). match with movie segments
6). repeat for 3 window sizes (10s, 20s, and 30s)
7). modularity index measures
8). compute anti-correlations quantitatively/qualitatively...
9). download rs-fMRI data for more comparisons...
10. to be continued...