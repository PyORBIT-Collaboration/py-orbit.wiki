You can use Qt5 based GUI widgets in your pyORBIT scripts.
It will require **matplotlib** and **PyQt5** installation.

## Installing on Mac

1. Install Xcode, launch it, agree to all license agreements (! Important)
1. Run port 
   ```bash 
   sudo port install python27 py27-matplotlib py27-pyqt5
   ```
1. Make sure the new python is used 
   ```bash 
   which python
   ```
   You can use  port selection to change it
   ```bash
   sudo port select --list python
   sudo port select --set python python27
   ```
1. [Rebuild pyORBIT](https://github.com/PyORBIT-Collaboration/py-orbit)