# Welcome to the image2cnc wiki!

This page gives detailed instructions on how to use image2cnc with an example. You will need:

* python 3 (see https://www.python.org/downloads/)
* 3-axis CNC mill (like https://ooznest.co.uk/)
* Small router bit
* a suitable image
* a suitable piece of wood

## Instructions

Download the repository by clicking on **Download ZIP** under **Code**. (You only need **image2cnc-va.py** so you can just download this file if you prefer.)

[[https://github.com/s7711/image2cnc/blob/main/wiki/download_repo.png|alt="How to download the repository"]]

Right-click on **image2cnc-main.zip** and extract all the files (**Extract All...** in Windows, **Extract Here** on Raspberry Pi OS, etc.)

[[https://github.com/s7711/image2cnc/blob/main/wiki/dowloaded_repo.png|alt="Downloaded image2cnc-main.zip"]]

To keep things tidy make a new folder called "Carve1" and make a copy of **image2cnc-va.py** in this folder.

[[https://github.com/s7711/image2cnc/blob/main/wiki/folder_with_image2cnc.png|alt="Using the terminal to copy image2cnc-va.py to a new folder]]

Copy your image to this folder and rename it to **img.jpg**. The image must be in jpg format. For example, here I am using the image the image **tree_of_life.jpg** which is saved in the **images** folder of the repository.

[[https://github.com/s7711/image2cnc/blob/main/images/tree_of_life.jpg|alt="Tree of life example file"]]

This file is 700 x 714 pixels. Caved at 0.25mm per pixel the carving will be 175mm x 178.5mm.





