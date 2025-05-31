1. Download the OS of your choice's .iso file.
	- We will be using Ubuntu Server here.
2. Flash your USB using the imaging utility.
	- This will **WIPE** the USB completely.
3. **BACK UP** the computer before proceeding further.
	- We will be starting fresh when installing Ubuntu (as it will be the only OS running 24/7 anyway).
4. Plug the USB into the to-be server computer (I'm calling it PC from now on), and ensure the PC is completely shut down.
5. Turn on the PC while holding the appropriate key (*Option* or *Alt* on Mac, check your PC's specs online for the right key).
	- This will get you to the boot menu or similar screen where you can navigate to one.
6. Select the USB drive you just flashed.
	- This will trigger the installation steps for Ubuntu Server (or whatever you downloaded)!
7. You can essentially select the default options at this point. Very little input from us is required for our case. Be sure to de-select the "Set up this disk as an LVM group" when you see it, we won't need it. After you enter a name for the server and a username and password, make sure the "Install OpenSSH server" box is checked on the next screen. I skipped installing additional services during this process as well. The installation process will proceed, and you should be all set after a few minutes!
	- A helpful guide on the installation process! https://www.youtube.com/watch?v=K2m52F0S2w8
8. Run `sudo apt update` and `sudo apt upgrade` to bring all the packages on your all-new system up to date.
	- `sudo apt update` refreshes the system's list of available software packages from their repositories
	- `sudo apt upgrade` upgrades installed packages to the latest versions that are available from the repositories

9. Set necessary [[Configuration and Settings|configs and settings]]
10. Learn about [[Docker]] and Compose
11. Set up [[services and other tools|Services-and-Tools]]
12. Determine if I can host a website
	- Just going to use GitHub Pages for now.
13. Harden security
	- Followed suggestions from [imthenachoman/How-To-Secure-A-Linux-Server](https://github.com/imthenachoman/How-To-Secure-A-Linux-Server) and Lynis audit performed on the system itself.
14. Open Jellyfin, Immich, Minecraft, and other services to internet