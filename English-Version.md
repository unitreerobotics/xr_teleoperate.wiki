
⚠️ **Note:** This issue serves as a record and has not been tested on real hardware. It is for reference only.

## 1. Running Directly on macOS
After installing the Conda environment and all required libraries, the program can be launched. However, since macOS changed the default [subprocess creation method](https://docs.python.org/3.8/library/multiprocessing.html#contexts-and-start-methods) from `fork` to `spawn` starting from Python 3.8, this issue may occur:

> Changed in version 3.8: On macOS, the spawn start method is now the default. The fork start method should be considered unsafe as it can lead to crashes of the subprocess. See [bpo-33725](https://bugs.python.org/issue?@action=redirect&bpo=33725).

When launching the program, you may encounter this error:
```bash
Traceback (most recent call last):
  File "<string>", line 1, in <module>
  File "/Users/unitree/miniconda3/envs/tv/lib/python3.8/multiprocessing/spawn.py", line 116, in spawn_main
    exitcode = _main(fd, parent_sentinel)
  File "/Users/unitree/miniconda3/envs/tv/lib/python3.8/multiprocessing/spawn.py", line 126, in _main
    self = reduction.pickle.load(from_parent)
TypeError: __new__() takes 1 positional argument but 6 were given
```
One possible workaround is to explicitly set the subprocess creation method at the beginning of `teleop/open_television/television.py`:
```python
from multiprocessing import context
Value = context._default_context.Value

# This is for macOS because macOS uses spawn rather than fork when Python >= 3.8
import multiprocessing as mp
mp.set_start_method("fork")


class TeleVision:
    def __init__(self, binocular, img_shape, img_shm_name, cert_file="./cert.pem", key_file="./key.pem", ngrok=False):
        self.binocular = binocular
```
However, adding this code may introduce the following warning when launching the program, and its stability remains untested:
```bash
objc[12075]: +[MPSGraphObject initialize] may have been in progress in another thread when fork() was called.
objc[12075]: +[MPSGraphObject initialize] may have been in progress in another thread when fork() was called. We cannot safely call it or ignore it in the fork() child process. Crashing instead. Set a breakpoint on objc_initializeAfterForkError to debug.
```
## 2. Running on an arm-based Ubuntu 20.04 Virtual Machine with [orbstack](https://orbstack.dev/)
### 2.1 Issue with Installing nlopt on an arm System
nlopt does not have good support for arm architectures. Installing via pip install often fails, as seen in this issue: https://github.com/DanielBok/nlopt-python/issues/13.

Using conda install may appear successful, but the library might still not be importable in Python. A solution is to compile nlopt manually after installing the latest version of CMake. Clone the [nlopt repository](https://github.com/stevengj/nlopt) and follow the official installation instructions: [NLopt Installation Guide](https://nlopt.readthedocs.io/en/latest/NLopt_Installation/).

During `cmake ..`, make sure to specify the Python interpreter path. Here’s an example using [miniconda3](https://www.anaconda.com/docs/getting-started/miniconda/install):
```bash
cd ~
git clone https://github.com/stevengj/nlopt
cd nlopt
mkdir build && cd build
# Specify the Python interpreter path
cmake -DPython_EXECUTABLE=/home/unitree/miniconda3/envs/tv/bin/python ..
make -j8
sudo make install
# Now install nlopt via pip should ok
pip install nlopt
```
### 2.2 Display Issues in the Virtual Machine
Follow these steps:
1. Install X11-related libraries in the Ubuntu 20.04 virtual machine and configure display forwarding:
```bash
sudo apt update
sudo apt install -y libxcb-xinerama0 libxcb1 libx11-xcb1 libxcb-util1 libxrender1 libxkbcommon-x11-0 libxext6
sudo apt install -y x11-apps
export DISPLAY=host.docker.internal:0
```
2. Install XQuartz on macOS
Download and install [XQuartz](https://www.xquartz.org/). After installation, run:
```
open -a XQuartz
```
Then, check if the display variable is set correctly:
```
echo $DISPLAY
```
If the output contains /private/tmp/****/org.xquartz:0, it means XQuartz is running correctly.

3. Enable X11 network access
In XQuartz Preferences, go to the Security tab and enable Allow connections from network clients. Restart XQuartz afterward.

4. Grant X11 access permissionsOn macOS, run:
```
xhost +
```
5. Test the X11 display in the Ubuntu virtual machine
In the Ubuntu 20.04 terminal inside Orbstack, run:
```
xclock
```
If a clock window appears on macOS, it means the setup is successful.