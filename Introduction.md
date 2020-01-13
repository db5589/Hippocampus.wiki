# Decomposition of the hippocampus and its substructures

All images needed for code and results are oen next link:
https://drive.google.com/drive/folders/1g2mEC_Y6dAHasvZI3toIV5QH6VHKwC4V?usp=sharing

In this work we We review 27 patients with Parkinson’s disease whose hippocampal volumes are compared to the hippocampal volumes of 16 healthy subjects, with interest if sizes are changing. For this review, we additionally use 5 MR images of the brain and their masks of the hippocampus from laboratory Cobra lab. With Python functions elastix and parametrix from librabry elastix MR images and hippocampus masks from Cobra lab are rigidly and not rigidly aligned to all MR images of heathy and Parkinson’s patients. the individual person'’ hippocampal masks are then combined into one image using the Python function SimpleITK.LabelVoting(). From the obtained masks of the hippocampus we than read their volumes and compare them between healthy and sick persons. In conclusion we find that in the vast majority of the people with Parkinson’s disease, the volume of the hippocampus is not diminished, but in some cases it is rapidly evolving. 

Next are shown images from first affine transformation:
Control subjects: First row contains five MR images from Cobra lab. First column contains all Control subjects MR images.

![](https://raw.githubusercontent.com/db5589/Hippocampus/master/control_first_affine_urejeno.png)

Next are shown images from second affine transformation:
Control subjects: First row contains five MR images from Cobra lab. First column contains all Control subjects MR images.

![](https://raw.githubusercontent.com/db5589/Hippocampus/master/control_second_affine_urejeno.png)

Next are shown images from bspline transformation:
Control subjects: First row contains five MR images from Cobra lab. First column contains all Control subjects MR images.

![](https://raw.githubusercontent.com/db5589/Hippocampus/master/control_bspline_urejeno.png)

Next are shown images from first affine transformation:
Parkinson diseade subjects : First row contains five MR images from Cobra lab. First column contains all Parkinson diseade subjects MR images.

![](https://raw.githubusercontent.com/db5589/Hippocampus/master/parkinson_first_affine_urejeno.png)

Next are shown images from second affine transformation:
Parkinson diseade subjects : First row contains five MR images from Cobra lab. First column contains all Parkinson diseade subjects MR images.

![](https://raw.githubusercontent.com/db5589/Hippocampus/master/parkinson_second_affine_urejeno.png)

Next are shown images from bspline transformation:
Parkinson diseade subjects : First row contains five MR images from Cobra lab. First column contains all Parkinson diseade subjects MR images.

![](https://raw.githubusercontent.com/db5589/Hippocampus/master/parkinson_bspline_urejeno.png)

Next image compares mask of one of the hipoccampus from Cobra lab and mask that we get from Python function SimpleITK.LabelView():

![](https://raw.githubusercontent.com/db5589/Hippocampus/master/atlas_and_labelVolume_hippocampus_white_background.png)

6 images from different hippocampus of Parkinson diseade:
![](https://raw.githubusercontent.com/db5589/Hippocampus/master/6_hippocampuses.png)