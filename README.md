# squeezelite inside a squeezebox...

- rpi zero2 w
- picoreplayer

- install hifiberry dac (reboot etc etc)

- tce-load -wi ladspa.tcz ladspa-dev.tcz compiletc.tcz
- copy acdf to new place
- make it
- make install

echo 'usr/local/lib/ladspa/ACDf.so' | sudo tee -a /opt/.filetool.lst
echo 'etc/asound.conf'              | sudo tee -a /opt/.filetool.lst

pcp bu

- use asound.conf (replacing with /usr/local/lib/ladspa)

- set squeezelite output device to "makemono"
- 


Kernel cmdline (m1/c1/vicmd)
video=HDMI-A-1:480x640,rotate=270

![Example](20240720_172706.jpg)
