#from an expanded SD card w/ raspbian

sudo git clone https://github.com/rachelproject/rachelpiOS.git

#shift into new directory

cd rachelpiOS

#allow script to execute

sudo chmod 775 rachelpios

#execute script

./rachelpios

#you have to Y a lot and then enter a mysql password of rachel  at one point you have to enabled some apache mods:

proxy*

#that pretty much gets you all the system files (without yet installing KA-lite).  You'll see a RACHEL wrapper without any modules in it.  Kiwix is also not yet installed but the Apache passthrough is good to go.

Will keep updating over the next few days, but with Jonathan's release, I thought someone might want to do the whole thing for kicks.  It's technically possible to build a rachel now all from the command line.