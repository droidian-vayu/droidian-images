**Read [wiki](https://github.com/droidian-vayu/device-page/wiki)**

Droidian
========

Droidian is a GNU/Linux distribution based on top of Mobian, a Debian-based distribution for mobile devices. The goal of Droidian is to be able to run Mobian on Android phones.  

This repository is the canonical place to get Droidian Vayu images.

# About Vayu ports :
Today we have 3 working options :
1) The **current supported** port : The replacement of Droidian/Sailfish vendor with MIUI 12.5.9.0 : Droidian 101 + kernel 4.14-190 + MIUI 12.5.9.0 Vendor + Adaptations for Miui - **Stable** and **working**
2) The new kernel with MIUI 12.5.9.0 vendor : Droidian 101 + kernel **LTS** 4.14-355 + MIUI 12.5.9.0 Vendor + New adaptations - Stable today, but keeping it for advanced users.
3) Conventional (but **DEPRECIATED**), more stable and tested but with less features and with **call volume issues** : Droidian 101 + kernel 4.14-190 + Droidian/Sailfish Vendor (it's still possible but depreciated)   
      
This Readme explain how to install the option 1 (current supported). Other options are detailed on the Wiki. 

# About Wiki
The [wiki](https://github.com/droidian-vayu/device-page/wiki) have lot of useful info and advanced installation way.  
For beginning we recommend to follow the installation guide here.  

# Features & Usability
Features & Usability are [here](https://github.com/droidian-vayu/device-page/wiki) at the top of the Wiki.  

# CAUTION 
**Note that installing Droidian need to flash you phone and remove all existing data, you cannot recover files from userdata afterwards!**  
For advanced users it exists some ways to make multi partition and to install other OS, or other Droidian installations on the same phone.  

Installation guide
========
Do not use usb 3.0 ports for flashing, it can lead to problems  

The default password is - 1234  

## The recommended way
For installing Droidian 101 with Miui vendor (Option : 1 on the Wiki)   
Fastboot-flashable images are the recommended way to install Droidian.  
Fastboot-flashable image is device-specific, supports Full Disk Encryption, and makes use of the whole userdata partition.  

## Expected:
* [Unlocked bootloader](https://forum.xda-developers.com/t/guide-unlock-root-how-to-unlock-bootloader-flash-arrowos-v11-0-rom-and-root-xiaomi-poco-x3-pro.4267623/)
* Installed fastboot (like with [TWRP](https://dl.twrp.me/vayu/) or [OrangeFox](https://orangefox.download/device/61310755bb6a91af6a656d0d))
* Installed Android 11 firmware for Poco X3 Pro: https://xmfirmwareupdater.com/miui/vayu/stable/V12.5.9.0.RJUMIXM/ - NOTE : We need this particular version.

## Installation:

1. Download and extract latest rootfs image - [droidian-UNOFFICIAL-phosh-phone-xiaomi_vayu-api30-arm64-XXXXXXX.zip](https://github.com/droidian-vayu/droidian-images/releases/latest)
2. Reboot your phone to fastbootd (*not* the regular fastboot, you can access fastbootD by running `fastboot reboot fastboot` while already having the phone in regular fastboot mode (or, if you have TWRP/OrangeFox installed - "Reboot to fastboot" button actually makes the phone go into fastbootD)
3. Go to extracted directory (on the computer) from the downloaded image and run flash_all_except_vendor.sh script - `./flash_all_except_vendor.sh` in linux (you may need to run it with sudo) and flash_all_except_vendor.bat in Windows
4. Just wait till the process ends, the phone will reboot. The Droidian logo will appear for some time and disappear - wait and do not press anything until you see the lockscreen.

## ❗ After install ❗
After successful installation you might want to change password, turn on encryption, of course turn the mobile data on. You can find useful hacks and instructions in the following section.

You need to install few more packages : 

`sudo apt install libdroid-hal-lights droidian-quirks-firefox-gpu adaptation-xiaomi-vayu-miui-vendor adaptation-xiaomi-vayu-miui-vendor-configs`
   
Phoc has some random bugs, that have not been solved in Droidian repo, so you could install the corrected one :   

`wget https://github.com/droidian-vayu/droidian-phoc/releases/download/latest/phoc_0.47.0-1.git20261106162237.87a8083.next.phosh.0.47_arm64.deb`

`sudo dpkg -i phoc_0.47.0-1.git20261106162237.87a8083.next.phosh.0.47_arm64.deb`   

It is hosted on our Vayu Github and built by Github.   
