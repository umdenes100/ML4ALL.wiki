# Hello and welcome to Fall 2023 ENES100 Machine Learning documentation💯

## System Overview

Machine learning in ENES100 will be performed through the following devices:   
1. NVIDIA Jetson Nano   
2. ESP32 CAM Mission Module   
3. ESP32 CAM Training Module   

### NVIDIA Jetson Nano
Each team will receive a Jetson Nano to use for their mission. It will be used both to train a model, and execute the model live during mission runs. You will create a Python script and run it. Details for script specs are below.   

**Getting started**:   
***NOTE: the below is NOT YET IMPLEMENTED!!! Sorry for the delay, it will be ready soon!***          
1. SSH into the Jetson Nano using PuTTY.    
***NOTE: the IP may be unknown at this time: we are working on getting this up. For now, just use serial connection. For serial connection, check your device manager for the COM port and use speed 115200***    
2. Login with u: Jetson p: Jetson   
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
The training module will be used to collect data and train a model.   
Power the camera using the 5V and GND pins. The TX/RX is not necessary. Traverse to Mission_training.ipynb on the Jetson and run through the cells. **MAKE SURE YOU CHANGE THE IP ADDRESS IN THE TOP CELL TO THE IP ADDRESS OF THE ESPCAM**. To check the IP address, connect the `UOT` pin on the ESPCAM to the Tx pin (pin 1) on the Arduino and connect via serial on your laptop using an Arduino serial cable.    
If the ESPCAM loses power, re-run the **third** code cell, and last code cell. See specifics on the notebook.   
Once you collect data, set the epochs to `10` and hit train. After a while, you will have a trained module and live execution testing! After you are happy with the model, select save model. A file should appear, something like `my_model.pth`. This will be the module you use in the script, so keep track!    

## Script
Teams will create a script to process an image. Follow the example.py script. The main code you will change:   
1. `torch.load('model.pth')` will need to be changed to the model file that you saved from the training script.   
2. `def handler(image):` function is where you will mainly work. It's up to you what you want to send back based on the results of the model, but an easy way to do it is send the integer that matches with the category as defined in the array you trained. Meaning, if you trained with `CATEGORIES = ['hello
,'goodbye']`, a `0` would signal `hello` and a `1` would signal `goodbye`.    
3. Change to your team name in `client = JetsonWSClient.JetsonClient(handler, 'Team Name')`. **IMPORTANT: Make sure the team name matches that of your team name in the `Enes100.begin()` statement on your Arduino code**

## Questions, Comments, Concerns 
Send an email to your UTF, or to jstone14@terpmail.umd.edu for any bugs, suggestions, questions, comments, concerns, etc. 