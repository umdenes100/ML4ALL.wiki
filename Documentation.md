# Hello and welcome to Fall 2023 ENES100 Machine Learning documentation💯

# IMPORTANT UPDATES FOUND HERE:

## 11 / 14 UPDATES

https://docs.google.com/presentation/d/1B_9l-3GwKPFncMQJkWQAMJxx-PyQGbe8R9ZnoeHaWEo/edit?usp=sharing

## System Overview

Machine learning in ENES100 will be performed through the following devices:   
1. NVIDIA Jetson Nano   
2. ESP32 CAM Mission Module   
3. ESP32 CAM Training Module   

## Debugging Guide
https://docs.google.com/presentation/d/1qkfA7o0e3gm2R0QwMjUJ3AYuaotdTiDqKobu6C8LMw8/edit?usp=sharing    

### NVIDIA Jetson Nano
Each team will receive a Jetson Nano to use for their mission. It will be used both to train a model, and execute the model live during mission runs. You will create a Python script and run it. Details for script specs are below. Work will be done in a Jupyter Notebook (JNB), per instructions below.   

#### List of Commands   
The following commands can be used in the Jetson command line terminal.    
**Note**: These **cannot** be run inside the JNB container (i.e. they can't be run after an `enes100ml mission` call. If you are in the JNB container, run `exit` to exit the container to run these commands. When you first SSH into the Jetson, you will **not** be in the container, so these commands are fair game.    
     
1. `enes100ml` starts Jupyter Notebook (JNB) with **lesson material**.
2. `enes100ml mission` starts JNB with **mission material**.
Options for the above commands - optionally put these **after** the above :
* `nogit` skips the automatic git update. Recommended you **don't use this command** unless you are having issues with the automatic update.     
* `save` zips all student files and places the zip on the Jeton's home directory. Use scp on your personal computer to get the file onto personal computer. Example (windows): `scp jetbot@<IP_ADDR_OF_JETSON>:/home/jetbot/backup_name_section.zip C:/Users/user_name/Desktop`    
Or, use [WinSCP](https://winscp.net/eng/index.php)      
* `update` automatically updates code in student code base with code from global code base. Use this whenever there is a critical update that needs to be  implemented into student code bases. **IMPORTANT: THIS WILL OVERWRITE DATA! USE THE `save` COMMAND BEFORE RUNNING THIS!!!!!**     
* Note: the `save` and `update` commands DO NOT launch the container. They JUST save and update.    
3. `enes100ml list` lists current student codebase names. Use this if you forget yours 😅      
4. `enes100ml wifi`: run with options     
* `enes100ml wifi show` displays current WiFi connection as well as current IP address   
![image](https://github.com/umdenes100/ML4ALL/assets/99224714/904e1fe6-bf24-45a2-b63a-d6696f42cd50)
* `enes100ml wifi show all` displays current WiFi connection as well as all available wifi connections     
* `enes100ml wifi con <ID>` connects to a Vision System network specified by ID.    
Valid runs of this command are `enes100ml wifi con 1116` and `enes100ml wifi con 1215`. **any other ID will not work**.    
* `enes100ml wifi con down` disconnects from all networks. Use this to "restart" wifi adapter.      


**Getting started**:    
Instructions found in slide form here: https://docs.google.com/presentation/d/1g6nKM-r-1HrW16d0kVVTt5tLGeQEGb5v12X3qameKPg/edit?usp=sharing    
1. SSH into the Jetson Nano using PuTTY. Use the IP on the OLED.     
2. Login with u: jetson p: jetson    
3. Each team will create their own code base. Use the command `enes100ml mission` in the terminal    
4. Enter your team name and section. You have now created your code base.        
5. To re-access this later, run the same command and enter the same name and section. **Make sure name and section is something you will remember**. If you forget, type `enes100ml list` and see if your directory is there.    
6. You have now set up your code base!    

There will be 5 files:
1. Mission_training.ipynb: Use this to train your model with an ESP32 Cam Training Module (see below)    
2. example.py: an example communication script    
3. util.py: do not touch this plz    
4. dataset.py: do not touch this plz    
5. JetsonWSClient.py: do not touch this plz    

### ESP32 Cam Mission Module
Step by Step guide coming soon !          
There will be a set of ESP32 Cam mission modules available in each lab. Teams will use this during their mission to make a machine learning prediction using the getPrediction() function (see Library).   
A call to this function will:   
1. Take a picture using the ESP32's Camera   
2. Send this picture to the Vision System (VS)   
3. VS will send that picture to the Jetson   
4. Jetson will process this image using a pre-trained model (see below ESPCAM Training Module) as defined in the Python script teams will write (see below for script creation specs).
5. Jetson will return an **integer** prediction back to VS.   
6. VS will send this prediction back to the OTV.  

In order for the whole system to work, you must run the script on the Jetson as you perform the mission. Use launch a terminal in the Jupyter Notebook and run `python3 example.py`   

### Important:
The ESP32 Cam Mission Module will **replace** your WiFi module. It has the same functionalities and such.    

### ESP32 Cam Training Module
See Training Module step-by-step guide here: https://docs.google.com/presentation/d/1g6nKM-r-1HrW16d0kVVTt5tLGeQEGb5v12X3qameKPg/edit?usp=sharing

## Script
Teams will create a script to process an image. Follow the example.py script. The main code you will change:   
1. `torch.load('model.pth')` will need to be changed to the model file that you saved from the training script.   
2. `def handler(image):` function is where you will mainly work. It's up to you what you want to send back based on the results of the model, but an easy way to do it is send the integer that matches with the category as defined in the array you trained. Meaning, if you trained with `CATEGORIES = ['hello
,'goodbye']`, a `0` would signal `hello` and a `1` would signal `goodbye`.    
3. Change to your team name in `client = JetsonWSClient.JetsonClient(handler, 'Team Name')`. **IMPORTANT: Make sure the team name matches that of your team name in the `Enes100.begin()` statement on your Arduino code**

## Questions, Comments, Concerns 
Send an email to your UTF, or to jstone14@terpmail.umd.edu for any bugs, suggestions, questions, comments, concerns, etc. 