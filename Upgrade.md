## In place Upgrade

1. To upgrade an existing installation of Tomato64 you need to download the the **.tzst** file.  
This file contains the updated system libraries and binaries.
<img src="https://github.com/tomato64/tomato64/assets/2523667/02391084-5213-4170-b6f9-0f3aa92455a3" alt="drawing" width="500"/>
<br>
<br>
<br>

2. Then navigate to the "Upgrade" page.  
Select the .tzst and hit the "Upgrade" button.
<img src="https://github.com/tomato64/tomato64/assets/2523667/ef1606af-0b82-43a9-b2d1-7ee65adaae13" alt="drawing" width="400"/>
  
  
## Image Upgrade
If you're experiencing an issue or want a more clean upgrade, you can instead in Proxmox delete your disk and create a new one with a new image. There's no need to completely destroy and create the whole VM.
To do this
1. Stop the Tomato64 VM
2. Navigate to &lt;Your VM&gt; -> Hardware. Then detach and then delete your Hard disk. Then import the new disk and attach it as found in the Installation guide.