# Hardware

[Pinout Scheme](http://www.raspberrypi-spy.co.uk/wp-content/uploads/2014/07/Raspberry-Pi-GPIO-Layout-Model-B-Plus.png)
- RPI-GPIO-2 - _red_ - RelayModule-VCC
- RPI-GPIO-16 - _purple_ - RelayModule-in1
- RPI-GPIO-18 - _green_ - RelayModule-in2
- RPI-GPIO-20 - _black_ - RelayModule-GND
- RPI-GPIO-22 - _blue_ - RelayModule-in3

## Components
- Stereo audio volume control: [PGA2311](http://www.ti.com/lit/ds/symlink/pga2311.pdf)

## RaspberryPi layout
![image](https://hackster.imgix.net/uploads/attachments/218603/6sQiFTKXhZptFiGnPlsc.png "schema")

# RaspberryPi
## Connecting
ssh pi@raspberrypi

- Username: pi
- Password: <on the box>

## Set-up
*OS*: Raspbian Lite

    # update system
    sudo apt-get update

    # set up source code
    sudo apt-get install git
    mkdir ~/git
    cd ~/git
    git clone https://github.com/arconautishche/AudioController.git
    mkdir /opt/audio
    ./install.sh

    # install dependencies
    sudo apt-get install python3-pip
    sudo python3 -m pip install RPi.GPIO
    sudo python3 -m pip install spidev
    sudo python3 -m pip install web.py
    sudo apt-get install libasound2-dev
    sudo python3 -m pip install pyalsaaudio
    sudo apt-get install mpg123

    # install raspotify
    curl -sL https://dtcooper.github.io/raspotify/install.sh | sh

**Edit boot configuration**: with `sudo nano /boot/config.txt`:

    dtparam=spi=on  # line to uncomment in order to enable spi, requires restart
    audio_pwm_mode=2  # to avoid issue with noice on audio jack out

### Configure autostart
from: <http://www.instructables.com/id/Raspberry-Pi-Launch-Python-script-on-startup/>

    sudo crontab -e

in crontab file, add following line:

    @reboot /opt/audio/launch

### Configure librespot (raspotify) to update the AudioController
from: <https://github.com/librespot-org/librespot/wiki/Options>
Edit Raspotify config file with `sudo nano /etc/default/raspotify`

    OPTIONS = "--onevent curl"


## Testing and operating
- Check python services running: `ps -aux | grep python` (current process shown as well)
- Kill service: `sudo kill <process_id>`
- Manually start service: `./launch.sh`
