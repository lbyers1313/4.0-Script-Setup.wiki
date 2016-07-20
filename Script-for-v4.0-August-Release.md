##Setting up your test environment
1. Install Postman, a tool for testing webservices   
-Chrome Web Store   
-https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop   

2. Download the latest binaries from TeamCity
-https://teamcity.portalarchitects.com/viewType.html?buildTypeId=SkySyncVnext_Bundle   
-Artifacts tab > SkySync.zip   

3. Import SkySync.postman_environment.json into Postman   
-File is located here https://github.com/portalarchitects/skysync-vnext/tree/develop/Developers     
-If you do not have Git installed, you will need to copy the file to notepad and save locally with the same title      
-In Postman, top right drop down select Manage Environments (drop down defaults to No Environment)   
-Manage Environments > Import   

4. Import SkySkync Collection   
-Goto https://github.com/portalarchitects/skysync-vnext/tree/develop/Developers   
-Towards the bottom of the page under Postman section, click link to import SkySync Shared Collection   
-Since you have Postman open, it will automatically import   
-Verify in Postman by clicking on Collections which is located on the left side under the search bar   
-Collection will be SkySync with 4 directories: Authenticate, Connections, Jobs, Security   

5. Launch Powershell   
-change directory to where your binaries are located     

6. Create your database   
-create the database using .\skysync.exe db install   

7. Generate your license   
-Right now, it is not wired up to the license server   
-Generate license using .\skysync.exe license generate   
-This will generate a license in the correct spot with all features enabled   

8. Create default user   
-Create a default user using .\skysync.exe users add admin $env:SKYSYNC_ADMIN_PASSWORD Administrator   
-Where SKYSYNC_ADMIN_PASSWORD is just an environment variable and "Administrator" is the display name  

9. Start SkySync
-launch SkySync using .\skysync.exe    

Now you are running. Open PostMan and continue to the next section   
