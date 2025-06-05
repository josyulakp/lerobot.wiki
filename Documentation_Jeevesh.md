## Installation and Setup

### 1. Create a new env

```bash
conda create -y -n lerobot python=3.10
```

Then activate your conda environment (do this each time you open a shell to use lerobot!):

```bash
conda activate lerobot
```

### 2. Clone LeRobot:

```bash
//git clone <https://github.com/huggingface/lerobot.git> ~/lerobot
git clone https://github.com/josyulakp/lerobot.git
```

### 3. Install ffmpeg in your environment:

When using `miniconda`, install `ffmpeg` in your environment:

```bash
conda install ffmpeg -c conda-forge
```

### 4. Install LeRobot with dependencies:

```bash
cd ~/lerobot && pip install -e .
```

### 5. Find the USB ports associated to each arm

### a. Run the script to find port

To find the port for each bus servo adapter, run the utility script:

```bash
python lerobot/scripts/find_motors_bus_port.py
```

> On Linux, you might need to give access to the USB ports by running:
> 
> 
> ```bash
> sudo chmod 666 /dev/ttyUSB0
> sudo chmod 666 /dev/ttyUSB1
> ```
> 

### b. Update the ports in [configs.py](http://configs.py/)

update the **port** default values of `SO100RobotConfig`  in: *lerobot → common → robot_devices → robots → [configs.py](http://configs.py/)*

### 6.Calibrate the arms

```bash
python lerobot/scripts/control_robot.py \
  --robot.type=so100 \
  --robot.cameras='{}' \
  --control.type=calibrate \
  --control.arms='["main_follower"]'
```

![image.png](attachment:1a7950eb-4540-4c7c-8ed9-5f0e81e7156c:image.png)

> ***NOTE: White is the opening part of gripper ensure it is out ward to calibrate for 5th joint carefully, in rotated position , 1st , 5th joints should be rotated in same direction for both arms.***
> 

### 7. Teleoperate

```bash
python lerobot/scripts/control_robot.py \
  --robot.type=so100 \
  --robot.cameras='{}' \
  --control.type=teleoperate
```

## Problems Faced

### Fail in group read.

1. It is working if we read individual ✅
2. By running, `\home\Documents\Perceptyne\lerobot_misc\communocation_check.py` suggests that it is able to read until group of 3. **not >3.**

### Fix:

- Changed sdk to custom sdk → [[Raw Download Link](https://files.waveshare.com/wiki/Bus-Servo-Adapter-(A)/STServo_Python.zip)](https://files.waveshare.com/wiki/Bus-Servo-Adapter-(A)/STServo_Python.zip)
- `wait_length = (6 + data_length) * param_length`  → `wait_length = (6 + data_length) * param_length + 100` #only 100 is working not less than 100.
    - ***Line changed:**  sdk → python_protocol_handler → syncReadRx()*
    - Also, sometimes its working for ~50.

### Even single read is slow

Output for single motor teleoperation:

```bash
INFO 2025-05-23 12:51:40 rol_utils.py:82 dt:45.88 (21.8hz) dtRlead:17.38 (57.5hz) dtWfoll: 0.43 (2341.0hz) dtRfoll:28.02 (35.7hz)
```
- Potential Issues:
    - Baud rate ❌
    - Cable ❌
    - Communication from motor *(How to findout)*
    - usb serial communication ❌

## Debugging files

- `find_motors.py`  → Search for all available motors
- `low_latency.py`  → Set the USB_LATENCY to 1ms
    - Works only on FTDI (mine is CP2102 {default 2ms})
- `port_sniffer.py` → Will read the specified port continuously
- `read_whole_memory.py`  → Reads whole ST_memory table of specified port and ID’s
- `test_baudrate.py`  → Will try setting different baudrates b/w esp32 and usb port
    - Should push a dynamic baud changing code to esp32 before running this
- `test_freq.py`   → Reading frequency of both arms
- `test_write.py`  →  Move follower arms to way points(#2) and capture them and write them to move whole arm in a given trajectory.
- `write_memory.py`  →  Writes given value to a given name in memory for multiple ID’s.


## Data Collection

After you are able to teloperate, collect the data by following below procedure.


1. Connect to cameras
    1. Run `python lerobot/common/robot_devices/cameras/opencv.py \
    --images-dir outputs/images_from_opencv_cameras` to find cameras
    2. or `ls \dev\video*`  to find camera indices
    3. Run `gst-launch-1.0 v4l2src device=/dev/video2 ! videoconvert ! autovideosink` to view the camera 
        1. Before running this download gstreamer using https://gstreamer.freedesktop.org/documentation/installing/on-linux.html?gi-language=c
    4. Change in configs the ids of cameras and fps , etc…
    5. To find serial no of realsense run with random , it will only give a correct value available.
2. Record data on local + hub
    1. Create a token(in your hugging face account settings) and add it to CLI by running:
        
        `huggingface-cli login --token ${HUGGINGFACE_TOKEN} --add-to-git-credential`
        
        Find the token by creating or i had it in passkeys in Notion → Perceptyne
        
3. Start Recording

```bash
python lerobot/scripts/control_robot.py \
  --robot.type=so101 \
  --control.type=record \
  --control.fps=30 \
  --control.single_task="Grasp a lego block and put it in the bin." \
  --control.repo_id=${HF_USER}/so101_test \
  --control.tags='["so101","tutorial"]' \
  --control.warmup_time_s=5 \
  --control.episode_time_s=30 \
  --control.reset_time_s=30 \
  --control.num_episodes=2 \
  --control.display_data=true \
  --control.push_to_hub=true
```
- *Instead of `HF_USER` provide your Hugging Face Username.
- `→`  to end episode / resetting and proceed further.
- `←`  to rerun the present episode from start
- `Esc`  to stop recording and upload till collected.


## Feetech's SC Servo debug
NOTE: We can update firware only using windows.For linux we can debug and access memory table using https://github.com/Kotakku/FT_SCServo_Debug_Qt
1. Clone the gitee repo using following command:
    
    ```bash
    git clone https://gitee.com/ftservo/fddebug.git
    ```
    
    or download from https://gitee.com/ftservo/fddebug/tree/master
    
2. Check the version and download appropriate:`(fddebug-> Readme.md)` .
    1. For STS use 1.9.8 or higher
3. Download the debug tool using FD.exe
4. Select Baud , port and click on Open to open the port.
    
    ![image.png](attachment:b3328c7c-1e01-41bf-bc86-7d775e768a0e:image.png)
    
5. To upgrade , go to upgrade and select irware file if there or click on online to get the latest available firmware and update.
    
    ![image.png](attachment:8bc6097b-9c04-4244-a799-98f2fbab29e3:image.png)