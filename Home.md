# Welcome to the image2cnc wiki!

This page gives detailed instructions on how to use image2cnc with an example. You will need:

* python 3 (see https://www.python.org/downloads/)
* 3-axis CNC mill (like https://ooznest.co.uk/)
* Small router bit (like [Europa tools 3133030200](https://gbrengineering.com/2mm-solid-carbide-ball-nosed-2-fluted-slot-drill-mill-europa-tool-3133030200-9491-p.asp))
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

This file is 700 x 714 pixels. Caved at 0.25mm per pixel the carving will be 175mm x 178.5mm (including the white border around the image, which isn't necessary).

Open image2cnc-va.py in a text editor (Notepad in windows, nano on Raspberry Pi OS, etc. I have used Geany here). Check through all the "definitions" to make sure they are sensible and correct for your carving.

[[https://github.com/s7711/image2cnc/blob/main/wiki/parameters_in_editor.png|alt="Carving parameters shown in editor"]]

For this image set the parameters as follows:

* **px2mm = 0.25** will carve this 700 x 714 pixel image with dimensions 175 x 178.5 mm. Change to, say, 0.5 to carve an image 350 x 357 mm. Another way to view this parameter is that it is the spacing between the parallel lines used as a finishing cut.
* **decimation = 4** will speed up the carving by skipping y-axis rows until the final depth cut. With px2mm set to 0.25 a decimation of 4 will mean the rough cuts are done at 1 mm spacing and with a depth of passCut. You have to decide whether your cutter is strong enough to take off this amount of material. My 2 mm cutter from ebay manages to cut pine at this rate but I might change the parameters for a strong oak. The speed up is significant, this caving takes about 1.5 hours, but would take more than 2.5 hours if all passes are cut at full resolution.
* **finalDecimation = 1** can be used to skip lines on the final depth. Not sure why I added this as it is probably better to prepare the image with a different resolution. I recommend leaving it at 1.
* **whiteCut=0.0** is the depth in mm for a white pixel. The tree of life image is intended to be cut with black deeper than white. Most of my carving is done with white at Z=0 and black negative. The program should work the other way but I have not tested it much. Take care if you swap and make white deeper than black. (Or invert your image before carving and play it safe).
* **blackCut=-4.0** is the depth in mm for a black pixel. For the tree of life 4 mm depth gives an effective carving.
* **passCut=2.0** will limit how much material can be removed at a time. In this case blackCut is set to -4.0 mm and passCut is set to 2.0 mm. The whole image will be carved twice, once with a maximum depth of 2 mm and then with a maximum depth of 4 mm. Setting passCut=1.0 will cause the image to be carved 4 times, at a maximum of 1 mm, then 2 mm, then 3 mm and finally at 4 mm. This can be used to limit the force on the cutter.
* **blurRadius=2.0** (different to the defaults). Blurring the image can be used to remove sharp transitions. With a ball cutter that is much larger than the px2mm value you won't get a sharp transition anyway. Flat cutters tend to leave distinct carving lines which require a lot of tidying up afterwards so I don't use them much. You may want to experiment with blurring to achieve the effect you want. (See the output image img_compensated.jpg to see the effect without having to actually carve each change.)
* **toolRadius=1.25** is the tool diameter in mm. My original version just cut to the depth of each pixel. Because the cutter is much bigger than the pixels, proud features were removed whereas cut/deep features were exaggerated. For example, my 2 mm cutter would cut a 2 mm hole for one black pixel surrounded by white pixels and blurring never quite removed this problem. In this version the depth is calculated by looking at all the surrounding pixels and only going to the depth that intersects with the highest pixel. This effectively gives the opposite effect and highlights proud features and doesn't cut deep ones. By using a smaller toolRadius than the actual tool and changing the blur you can change the emphasis between deep and proud features.
* **tool='ball'** selects the shape of the cutter. Only 'ball' and 'flat' are implemented, no 'V' shape, sorry. This is used with the toolRadius to search the surrounding pixels. 
* **safeHeight=1.0** will be used go G0 travels and the start of each new line.
* **feedRate=2000** is the feed rate for G1 travels, when the tool is cutting in mm/min.
* **plungeRate=500** is the speed that the cutter will plunge into the material in mm/min. Note that there is no fancy helix used and it will drive straight down. This seems to work with my cutter into wood.

These are the only parameters that need to be changed. Do not change any of the other variables (like lastX). The final parameters that I used are: (changed blur highlighted)

[[https://github.com/s7711/image2cnc/blob/main/wiki/parameters_in_editor_2.png|alt="Final parameters in editor"]]

Save the file. Next run the python program. Open a command window or terminal and change directory to your Carve1 folder. Execute the command **python image2cnc-va.py**. The full list of commands I used is shown in the image below:

[[https://github.com/s7711/image2cnc/blob/main/wiki/run_command.png|alt="List of commands to copy the files and run image2cnc in this example"]]

You should have two new files:

* **img.nc** is the generated g-code
* **img-compensated.jpg** is how **img.jpg** was changed by blurring and depth compensation

Open **img-compensated.jpg** and check that it is what you expect. I usually find it to be disappointingly blurry, but that's what happens when you use a 2 mm too to carve every 0.25 mm! For this example the compensated image I got is:

[[https://github.com/s7711/image2cnc/blob/main/wiki/tree_of_life_compensated.jpg|alt="Tree of life blurred and compensated for depth"]]

You should also check your gcode using a gcode viewer, like http://jherrm.com/gcode-viewer/. Open the web page and drag **img.nc** into the page. This viewer does struggle (especially on a Raspberry Pi) with large gcode files. Go to gcodeIndex at the top-right of the page; click and drag to view more or less of the gcode. The viewer is shown in the image below:

[[https://github.com/s7711/image2cnc/blob/main/wiki/tree_of_life_gcode.png|alt="Example gcode view"]]

Finally it is time to start cutting. Here is the cutter that I used:

[[https://github.com/s7711/image2cnc/blob/main/wiki/Ball_end_cutter_2mm.jpg|alt="2 mm ball end cutter"]]

The work co-ordinate origin/zero is set at the bottom left so that the image will be carved centred on the woodwork. The paper is used to set the zero on the wood.

[[https://github.com/s7711/image2cnc/blob/main/wiki/set_work_zero.jpg|alt="Set work co-ordinates zero"]]

Here is a timelapse (x10) showing the rough, 2 mm layer being cut:

[[https://github.com/s7711/image2cnc/blob/main/wiki/rough-cut.gif|alt="x10 timelapse of rough cut for tree of life in MDF"]]

Followed by the finishing cut, down to 4 mm and lines at 0.25 mm:

[[https://github.com/s7711/image2cnc/blob/main/wiki/finish-cut.gif|alt="x10 timelapse of finishing cut for tree of life in MDF"]]

Finished 1 hour 38 minutes later:

[[https://github.com/s7711/image2cnc/blob/main/wiki/finished_tree1.jpg|alt="Finished carved tree of life in MDF"]]

[[https://github.com/s7711/image2cnc/blob/main/wiki/finished_tree2.jpg|alt="Finished carved tree of life in MDF"]]

Yes, I do wish I has set the Z0 higher. I suspect that the cold damp weather has warped by CNC bed slightly and/or I have something under the top of my wood and it isn't quite level.

Another version in pine. The strong contrast in the pine can cause the carving to be less visible.

[[https://github.com/s7711/image2cnc/blob/main/wiki/tree_in_pine.jpg|alt="Tree of life carved in pine"]]

I have craved some really bit images to create carved doors, you will need a lot of patience.

Enjoy!







