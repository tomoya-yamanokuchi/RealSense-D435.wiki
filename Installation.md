# Environment
Ubuntu 16.04 LTS

# Installation
- Add Intel server to the list of repositories
```
echo 'deb http://realsense-hw-public.s3.amazonaws.com/Debian/apt-repo xenial main' \
  | sudo tee /etc/apt/sources.list.d/realsense-public.list
```

- Register the sever's public Key
```
sudo apt-key adv --keyserver keys.gnupg.net --recv-key 6F3EFCDE
```

- Update list of repositories and usable packages
```
sudo apt update
```

- The below two lines will deploy librealsense2 udev rules, build and activate kernel modules, runtime library and executable demos and tools.
```
sudo apt install librealsense2-dkms librealsense2-utils
```

- If DKMS run correctly, the new module should be loaded
```
modinfo uvcvideo | grep "version:"
```

- Optionally install the developer and debug packages
```
sudo apt install librealsense2-dev librealsense2-dbg
```

- reboot 
```
reboot
```