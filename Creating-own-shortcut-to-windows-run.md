1. Start windows run by pressing WIN key + r
2. Type "regedit" in run and press "ok"

![image](https://user-images.githubusercontent.com/25320112/155345221-c3582ac9-be30-4a16-8eb1-ae832ce6da05.png)

3.GO TO - > Computer\HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\App Paths if you want to make shortcut works only on yours profile, or go Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths if you want to make shortcut to all users of your computer
![image](https://user-images.githubusercontent.com/25320112/155345526-38e55f55-7a87-42bd-9f54-249c911bbf1a.png)
4.Create new key and name him what you like to call app in my situation i called him eagle for Autodesk Eagle
![image](https://user-images.githubusercontent.com/25320112/155345864-3a79c0b5-a9d4-4c61-b5c3-d147d36a85f1.png)
5.In (default) add path to exe file in my situation is C:\EAGLE 9.5.2\eagle.exe
![image](https://user-images.githubusercontent.com/25320112/155347675-452cc024-9bd9-4f58-8b05-39e113d4938c.png)

6.Add new string called "Path" and add path to app folder in my situation is C:\EAGLE 9.5.2

![image](https://user-images.githubusercontent.com/25320112/155347084-5678b565-7661-4fe8-88cc-9218605e7ded.png)

7. You should have something like me

![image](https://user-images.githubusercontent.com/25320112/155348433-abf83efc-8bb1-450c-860f-3640b469b2f2.png)

8.After this close regedit and check it works.

![image](https://user-images.githubusercontent.com/25320112/155347333-ddd82b35-d92e-409c-87a5-4f44f6c57330.png)


