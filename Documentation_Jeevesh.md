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

### 4. Install LeRobot with dependencies for the feetech motors:

```bash
cd ~/lerobot && pip install -e ".[feetech]"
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
2. `\home\Documents\Perceptyne\lerobot_misc\communocation_check.py` suggests that it is able to read until group of 3. **not >3.**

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