# what-fixed-this
All things that fixed here 
(you also can edit this as u like, let's tell and help ourselves without any restrictions and reputation points.) 


#### 1. I can't use virtual box in ubuntu 22.04 lts and it shows this error "" 
```
WARNING: The vboxdrv kernel module is not loaded. Either there is no module
         available for the current kernel (3.19.0-47-generic) or it failed to
         load. Please recompile the kernel module and install it by

           sudo /sbin/rcvboxdrv setup

         You will not be able to start VMs until this problem is fixed.
```
###### Answer: run these commands and it will work 
```
sudo apt install build-essential linux-headers-$(uname -r) dkms
sudo /sbin/vboxconfig

```
