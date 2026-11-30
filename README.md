# Guide on using VSCode as your IDE instead of STM32CubeIDE
## Step 1
Make ioc file by configuring your STM board through STM32CubeMX.
## Step 2
Click "Generate Code" after selecting the build as Makefile.
## Step 3
Open your project on VSCode. Build your project:
```powershell
make
```
## Step 4 
Create a Github Repository for your code online. 
Then initialize Git and push your code.
```powershell
git init
git add .
git commit -m "INSERT MESSAGE"
git remote add origin [INSERT YOUR GITHUB REPO URL]
git push origin main --force
```
## Step 5
Trying running "make" in your terminal again.
To then push from local to remote with this command:
```powershell
git push --set-upstream origin main
```
## Step 6
Open the STM32CubeProgrammer application
1. Connect the board over USB (use a data-capable cable).
2. Open STM32CubeProgrammer and select **ST-LINK** in the connection dropdown.
3. Click **Connect**. If **Serial number** shows "No ST-LINK...", click the refresh button next to it and check the cable.
4. Open the **Erasing & Programming** tab on the left and click **Browse** to select your .elf or .bin in your project's build folder.
5. Tick **Verify programming** and **Run after programming**.
6. Click **Start Programming**.
