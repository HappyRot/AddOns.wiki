## First Install Option 1:
### WoWUp Initial Setup
**1.** Download and install "WoWUp with Curseforge" (https://wowup.io/)

**2.** Using the WoWUP addon click "Get Addons" and then "Install from URL"
![](https://i.imgur.com/9zAQr5c.png) <br/>

**3.** Paste the Github URL (https://github.com/HappyRot/AddOns) and press import. Then press "Install"
![](https://i.imgur.com/OK3uKA0.png) <br/>

**4.** That's it! WowUp will allow you to automatically update HeroRotation with all the rest of your addons :)

## First Install Option 2:
### Manual Initial Setup
**1.** Navigate to the home page of the github (https://github.com/HappyRot/AddOns). Click the green "Code" button and then "Download Zip" <br/>
![](https://i.imgur.com/BWYjZfq.png)<br/>

**2.** When the file finishes downloading extract these files into your WoW addon directory (C:\World of Warcraft\_retail_\Interface\AddOns) <br/>
![](https://imgur.com/a/epYJuEx)

**3.** That's it :). Launch WoW and enable the new Hero Addons!

## First Install Option 3:
### TortoiseSVN Initial Setup
**1.** Navigate to [https://tortoisesvn.net/downloads.html](https://tortoisesvn.net/downloads.html) and download the correct file for your system. 

**2.** Once the download completes launch the file. The default settings in the install are recommended

**3.** Download the InitialSetup.bat.txt file from HappyRotation discord FAQ section. Open the file with notepad and change the following to your WoW addons directory. Save the file. <br/>
![](https://i.imgur.com/brkfXcg.png)

**4.** Delete the .txt from the file name so it reads "InitialSetup.bat". Double click the file. <br/>

**5.** Click OK <br/>
![](https://i.imgur.com/jTe2Qdp.png) <br/>

**6.** If the following error message pops up click on Checkout <br/>
![](https://i.imgur.com/PizvO4h.png) <br/>

**7.** That's it :). Launch WoW and enable the new Hero Addons!

## Updating with TortoiseSVN
The manual method above will work to update if you wish. But there is a slightly easier way using a program called TortoiseSVN.

### TortoiseSVN Initial Setup
**1.** Navigate to [https://tortoisesvn.net/downloads.html](https://tortoisesvn.net/downloads.html) and download the correct file for your system. 

**2.** Once the download completes, launch the file. The default settings in the install are recommended

### Update Option 1

**3.** Download the "Update.bat.txt" file from HappyRotation discord FAQ section. Open the file with notepad and change the following to your WoW addons directory. Save the file. <br/>

**4.** Delete the .txt from the file name so it reads "Update.bat" <br/>

**4.** Run the .bat file. That's it :) You can now double-click this file whenever you want to update.

### Update Option 2

**3.** Navigate to your WoW addon folder (C:\World of Warcraft\_retail_\Interface\AddOns). Right click in a blank space and you should see this new option. Click "SVN Checkout..." <br/>
![](https://i.imgur.com/4stH2ux.png) <br/>

**4.** Input the following settings. Then click OK <br/>
Url of repository: `https://github.com/HappyRot/AddOns/trunk` <br/>
Checkout directory: _YourBaseWoWdirectory_`\_retail_\Interface\AddOns\` <br/>
![](https://i.imgur.com/jTe2Qdp.png) <br/>

**5.** If the following error message pops up click on Checkout <br/>
![](https://i.imgur.com/PizvO4h.png) <br/>

**6.** A new dialog box will pop up, once that is completed press OK.

**7.** From now on you can right-click anywhere in your addons folder and press this button to update <br/>
![](https://i.imgur.com/dHKyhnH.png) <br/>

**8.** The dialog box will open again and it will grab the newest files. Just press OK when it is finished