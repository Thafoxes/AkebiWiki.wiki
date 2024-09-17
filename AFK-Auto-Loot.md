# How to setup auto loot AFK for Akebi 

This post is to understand how to setup AFK auto loot using Akebi. 

> You can refer to my video here: [Youtube video](https://youtu.be/KIGe44NMjRc)


# Notice

**I won't be assisting setup in this thread, I have posted guide and videos and setup for you guys to follow it. It should be easy.**

**If you guys still dont understand, please do not use it. Is complicated and required lots of tweaking in teleport delays.**

## Don't understand english? Not my issue 
**But I don't understand english! Stop! It is not my responsible for not understanding english. Use translation or find someone else to help you setup. I don't think they would help you setup for different case and setting. I don't even help setting up unless I'm in mood.**

>[!WARNING]
> **Some chests that required solving puzzle may not work!**
>
>**The teleport files starting 4.3 will not longer update unless the original author continue or > someone take over the project. (Owner quit, server raided by Hoyoverse)**





# Manual auto loot/ farm using Akebi setting

#### If you do not wish to proceed too many setup and you want to do it manually, just follow the setting below and walk around.

 Open menu using ```F1``` or ```FN + F1``` if your key is default
   1. Turn on the following setup
      1. Godmode, Noclip (optional, if you want to fly around farming. Please set hotkey to toggle on off because some items cannot be collected with noclip on!) <br> ![Alt text](image-54.png) ![Alt text](image-56.png)
      2. Manual killing monsters setting
         1. ![Alt text](image-57.png)
      3. Autoloot
         1. Auto disable when bag is full (ON)
         2. Range under 150m
         3. Auto treasure (all option enable)
         4. Auto filter (all option enable) 
         5. ![Alt text](image-53.png)
      4. Auto destroy (tick all entity) range max  
         1. ![alt text](image-125.png)
      5. Auto puzzle (max range) all option 
         1. ![alt text](image-124.png)
      6. Speed around that figure should be okay
         1. ![Alt text](image-4.png) 
      7. Mob Vacuum
         1. ![Alt text](image-5.png)
      8. Interactive map, to show the location on the minimap.
         1. To open it refer here [How to open Interactive map](https://github.com/Thafoxes/AkebiWiki/wiki/Frequent-questions#3-how-to-open--show-interactive-map-settings)
         2. ![alt text](image-86.png)
      9.  Auto challenge
         1.  ![alt text](image-123.png)
         2.  You may leave off for auto start since it will be annoying if you walk around with it open and it will trigger when you are close. Interact it normally then it will try complete itself.
         3.  For the range, for completion and start, set it around 50% of the bar only.
      10. **Kill aura. Optional but requires manual hit enemy.**
         
         You may use Status Aura as alternative https://youtu.be/g9Flrennizk
         1. ![Alt text](image-6.png)
         2. Damage under 50% of the slide bar is enough. ![Alt text](image-7.png)


## Setting configuration download

Even if you are not using it for afk auto loot, using it to walk around open world will also does the same job for you.

> You can download the configuration from here: [Github Download link](https://github.com/Thafoxes/AkebiWiki/blob/main/My%20cfg%20template%204.6.cfg)

Refer image below to download `Raw files`

![alt text](image-119.png)

### How to import setting configuration in Akebi 
[Youtube link](https://youtu.be/67IHjLXErjc)



## Json files download from github 

<STRONG> DOWNLOAD BELOW !!! IF YOU CAN CAN'T SEE I DON'T KNOW HOW TO HELP YOU </STRONG>

**Json files Chinese Version:** [Json files Chinese Version](https://github.com/Xcating/Json_Integration "Thank you to these contributors")
 <br>

**Json files English Version:** [Json files English Version](https://github.com/Thafoxes/Json_Integration/tree/upstream/eng-translate "Thank you to these contributors")

### How to download all files from Github?

1. Click Code
2. Click download ZIP

> Alternatively you can download from Github Desktop to get update, instead having to download everything again!

<p style= "color: red"> The orginal creator has quit updating the Json files. Starting from 4.3, this project will not be updated unless someone takeover or donate the 4.3 Json files. </p>

![How to download all Json files in Github](https://github.com/Thafoxes/Json_Integration/assets/43284628/1772fc7f-cc08-4bec-a815-9f6b610433ef)

<font size = '6'> Export to own folder <br> </font>
<font style= "color: yellow"  size = '3'> PLEASE DO NOT USE WINDOWS COMPRESSION SOFTWARE, IS BAD ! IT WILL SHOW ERROR. PLEASE USE WINRAR OR WINZIP </font>

Download winrar here: [Winrar](https://www.win-rar.com/download.html?&L=0)
<br>you know how to download 

![Winrar download](https://github.com/Thafoxes/Json_Integration/assets/43284628/ea1a7d73-5332-4335-8921-344c3c090550)


<font size='4'>Your folder should look like this</font>
![Json content](https://github.com/Thafoxes/Json_Integration/assets/43284628/ea4082a8-568c-4bbc-a43f-dbadfb3f11a5)


## Find the map or area you want to AFK farm

1. Copy all the json files first
    

![Example open treasure chests](https://github.com/Thafoxes/Json_Integration/assets/43284628/c4bb3d06-ea90-4e52-82e0-39923340337c)

2. In your akebi folder, create a folder call ```teleports```
![teleports folder](image.png)
3. Paste json into the ```teleports``` folder
![Json files](image-1.png)
4. Launch your akebi
5. Open menu using ```F1``` or ```FN + F1``` if your key is default
   1. Turn on the following setup
      1. Godmode <br> ![Alt text](image-54.png)
      2. Autoloot
         1. Auto disable
         2. Range under 150m
         3. Auto treasure (all option enable)
         4. Auto filter (all option enable) 
         5. ![Alt text](image-53.png)
      3. Auto destroy (tick all entity) range max
      4. Auto puzzle (max range) all option
      5. Speed around that figure should be okay
         1. ![Alt text](image-4.png) 
      6. Mob Vacuum
         1. ![Alt text](image-5.png)
      7. **Kill aura. Optional but requires manual hit enemy.**
         1. ![Alt text](image-6.png)
         2. Damage under 50% of the slide bar is enough. ![Alt text](image-7.png)
# How to use Custom teleport in menu
![Usage](image-8.png)

1. Enable first
2. Follow the sequence:
   1. ![Alt text](<Screenshot 2024-01-13 221552.png>)
   2. Press reload at last at the end.
   3. Make sure is select first, if not click the select at the first one ![Alt text](image-9.png)
3. Enter the game
4. Once enter the game and ready, click the **auto perform**
   1. ![Alt text](image-10.png)

> [!IMPORTANT]
>
> Normal TP starting starting from 4.6 may have issues with skipping teleports!
>
> Please use `Fast Teleportation` in `Teleports` tab + `Noclip` in the `Player` tab.
> 
> ![alt text](image-121.png)
> ![alt text](image-122.png)

5. Adjust to 10 seconds - 17 seconds depends on your internet speed.
  >[!TIP] 
   At this point you might want to adjust your delay for your case in order to get all the material before teleport to another place.
1. Wait until it done.
   1. ![Alt text](image-12.png)
2. Remember to turn off auto perform! VERY IMPORTANT

> [!NOTE]
> You May use Quick TP to solve the Teleport not working issues on some json files.
> Normal TP might miss some areas.



> [!CAUTION]
> Remember to turn off auto perform after finished! VERY IMPORTANT
> 

### There you go! You made yourself a afk auto loot.

# How to swap Json file while Akebi running AKA: Hotswapping json files

A video guide can be seen in here:   [Hotswap Json files](https://youtu.be/SMZlITVtjc0?si=XefwhAH56DR2ijwz)

1. Find the Json files you want to farm
2. Copy all the Json files in the folder
3. in the ```teleports``` folder, delete all json file then paste new json files in.
4. In your game , follow step:
   1. ![Alt text](<Screenshot 2024-01-13 221552.png>)
5. Repeat process in [How to use custom teleport in menu](#how-to-use-custom-teleport-in-menu)

# QnA

## 1. Can I use enable interporlation?
   1. Yes, but enable ```noclip``` in ```player``` tab. It might farm along the journey?
## 2. What is interpolation?
   1. Basically is just glide to the place you want to collect chests.
## 3. Can I use fast teleportation?
   1. Not recomended as position will be a bit off as game doesn't render fast.
## 4. Can I put all Json files into the folder?
   1. I won't recomend to put everything into the ```teleports``` as there is a chances your game might crash or lost teleport due to teleport failure. You will lost progress if that case. Please do it folder by folder
## 5. Kill aura is danger function, is it really okay to use it?
   1. Just follow my setting, you will be fine!
## 6. Some chests doesnt solve for me!
   1. Auto loot/chests doesn't solve 100% of the puzzle, only 80% of the puzzle. Especially the **sequence puzzle** chests!
## 7. I got internet issue on Akebi but my internet is working! 
![Alt text](image-58.png) 
   1. Try use VPN, recomend WARP vpn or change DNS to 1.1.1.1







