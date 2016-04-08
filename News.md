# March 8, 2016

There's been a lot of changes to rachelpiOS over the past couple weeks. This is in the lead-up to a new RACHEL Pi 2 Spanish build. Here's what's changed:

* We now wrap `kiwix-serve` with a script called [`rachel-kiwix-start.pl`](https://github.com/rachelproject/rachelpiOS/blob/master/files/rachel-kiwix-start.pl). This script rebuilds the kiwix `library.xml` file whenevery you start kiwix, with whatever zim files are in the modules directory. This means that adding/removing zim based modules is much easier, as you don't have to update the library file manually or worry about where kiwix is installed. Just rsync any zim-based module from [the RACHEL module repository](http://dev.worldpossible.org/cgi/rachelmods.pl), and you only need to run `service kiwix restart` or reboot. We modified  [`init-kiwix-service`](https://github.com/rachelproject/rachelpiOS/blob/master/files/init-kiwix-service) script that goes into `/etc/init.d/kiwix` to use this new library-building wrapper.

* Related to the above, we now include `kiwix-sample.zim` and `kiwix-sample-library.xml` that will let you know that kiwix is installed and working even if there are no zim-based modules installed.

