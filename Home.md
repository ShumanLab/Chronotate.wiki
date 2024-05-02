Step-by-step guide for installing Chronotate on macos:

1.	If Anaconda is not already installed, follow the instructions here to install: https://docs.anaconda.com/free/miniconda/miniconda-install/  
2.	Clone or download the Chronotate repository from gitub  
3.	Unzip the folder to a convenient directory  
4.	Turn off keyboard repeat in your operating system settings (steps to do so may vary depending on OS)  
a.	Apple menu > System Settings, then click Keyboard in the sidebar  
b.	Drag ‘keyboard repeat rate’ slider to ‘off’  
5.	Launch a conda terminal  
6.	Create a conda environment using the command: `conda create --name chronotate`   
a.	By default this should create a python 3 environment with python 3, tkinter (tk), and pip installed  
7.	Activate the new conda environment using: `conda activate chronotate`  
8.	Type the following commands to install the remaining dependencies:  
a.	`conda install pandas`  
b.	`conda install pillow`  
c.	`pip install av==11`  
d.	if pip was not installed by default in step 4, install with: `conda install pip`  
9.	use cd command to change directory to the unzipped folder from step 3:
a.	ex: `cd /Users/Username/Desktop/Chronotate-main`  
10.	run chronotate with: `python Chronotate.py`  
11.	click the customize key binds button  
12.	set the keboard shortcut for each function by clicking the relevant button and then tapping the desired key  
13.	Load a sample video to confirm successful installation  



