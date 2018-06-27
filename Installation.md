# Installing Pacu
## Prerequisites

#### Tools for running Pacu
- [Python3](https://www.python.org/downloads/)
  - [Linux](https://www.python.org/downloads/source/)
  - [MacOS](https://www.python.org/downloads/mac-osx/)
  - [Windows](https://www.python.org/downloads/windows/)
- [pip](https://pip.pypa.io/en/stable/installing/)
- [git](https://git-scm.com/) (Optional)
  - [Linux](https://git-scm.com/download/linux)
  - [MacOS](https://git-scm.com/download/mac)
  - [Windows](https://git-scm.com/download/win)

Pacu is a relatively simple program that requires Python 3 and pip to handle any module dependencies.

## Get Installation File 

### Installation with Git.
1. Enter directory where you want to install Pacu.
1. Enter `git clone https://github.com/RhinoSecurityLabs/pacu.git`
1. Pacu will automatically be downloaded and installed to the current directory. 

### Installation without Git

1. Download the source as a zip file from [https://github.com/RhinoSecurityLabs/pacu](https://github.com/RhinoSecurityLabs/pacu), and extract to `./pacu`.
2. Enter the `./pacu` directory (the one with `pacu.py` in it.)
3. In your commandline of choice, run `pip3 install -r requirements.txt`. This will install the Python libraries upon which Pacu depends.
4. Pacu is now installed, and you may run `python3 pacu.py` to begin using the tool.

## Update Dependencies

1. Navigate to the same directory as `pacu.py` and `requirements.txt`
2. Enter in the command `pip3 install -r requirements.txt`
3. Pip should install all depedent modules for Pacu automatically

## Start Pacu

1. Navigate to the same directory as `pacu.py`
2. Enter in the command `python pacu.py`
3. Pacu should now be installed and running properly  
   - For further instructions, refer to the [Quick Start Guide](https://github.com/RhinoSecurityLabs/pacu/wiki/Quick-Start-Guide)