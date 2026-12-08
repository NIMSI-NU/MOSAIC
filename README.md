# MOSAIC
MOSAIC, or Moving Object Segmentation under Adverse Imaging Conditions, is a Python library (and soon to be application) that allows for segmentation of high-speed images when imaging conditions change or are unknown. The output is a binary mask of the region that is of interest.
## Installation
Installation of MOSAIC is currently under development and has not been tested on macOS/Linux systems. Please notify the authors if issues arise.
The necessary libraries are PIL, scikit-image, scipy, and numpy. Matplotlib is another recommended library, but it is not necessary for basic usage at this time.

Below is a simple method for installation using PyPI
```
$ git clone https://github.com/Garrett-Mathesen/MOSAIC.git
$ pip install -e .
```
It is as simple as that, in theory

## Basic Usage
Included in the repository is a 'test_mosaic.py' file, which will run MOSAIC on a folder with given frame numbers. It is important that that the image files in the folder have a format of 'any_file_name_#####.tif'. There is no limit on the number of digits, but the frame numbers you reference will be the same as the file number. It must be an integer.

An important file is the 'props.json' file, which defines the properties of the processing and segmentation. If the variable 'isMoving' is 'True', then the 'toolpathFile' variable must be given or else the program will throw an error. Details on the formatting for the props.json and toolpath file are given in another section.

The files that are processed will be saved to the same experimental folder for simplicity, with a new folder being generated for the process images and segmentation images separately.

## Citation
This work was submitted to the International Symposium on Flexible Automation 2026 in Okayama, Japan. It was accepted and fast-tracked for publication in the Journal of Manufacturing Processes. The link is [here](https://doi.org/10.1016/j.jmapro.2026.09.058) for the published paper paper. The open-acess arXiv link is [here](https://arxiv.org/abs/2606.16186). 

The article should be cited as the following:
G. Mathesen, K. Mumm, C. Taylor, and J. Cao, “MOSAIC: Mobile object segmentation under adverse imaging conditions for rapid L-PBF keyhole behavior characterization,” Journal of Manufacturing Processes, vol. 177, pp. 1–10, Nov. 2026, doi: 10.1016/j.jmapro.2026.09.058.
