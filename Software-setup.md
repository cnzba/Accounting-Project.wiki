## Setting up your development environment

1. Install an editor
   * [Visual Studio 2017 Community](https://docs.microsoft.com/en-us/visualstudio/install/install-visual-studio) v15.9+, or
   * [Visual Studio Code](https://code.visualstudio.com/) and its [C# extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp), or
   * Other editor of your choice

2. Install the [.NET Core 2.2.0 SDK](https://dotnet.microsoft.com/download/dotnet-core/2.2) or later. This step is not needed for Visual Studio 2017 Community as it is installed by the VS2017 installer.
If you are not sure if you have it or which version you have by open a terminal an run this code.
   - `dotnet --list-sdks`
in my case I have all this versions
![image.png](/.attachments/image-83fac553-9d91-48d0-a624-3db3d527ced9.png)

3. See [step 1 of the Angular QuickStart](https://angular.io/guide/quickstart) to install Node.js, NPM and the Angular CLI. If you already have these installed, you can check your versions from the command line: 
   - `node -v` >= 11.10.0
   - `npm -v` > 6.7.0
in my case after execute them I get this
![image.png](/.attachments/image-352a7861-d9fe-42f8-b595-a90743c50049.png)


   - `ng -v or ng v` >= 7.3.2
in my case after execute them I get this
![image.png](/.attachments/image-f06ac2de-73f2-42c3-a4dc-6e77bdb7621e.png)
4. Get a copy of the code from the [repository](https://cbanewzealand.visualstudio.com/Accounting%20Software/_git/CBA%20Accounting). Note there are two repositories within the **Accounting Software** project. You want the GIT repository **CBA Accounting**.
See [Get Started with GIT and VSTS](https://docs.microsoft.com/en-us/vsts/git/gitquickstart?tabs=visual-studio) and [Clone an existing GIT repo](https://docs.microsoft.com/en-us/vsts/git/tutorial/clone?tabs=command-line) for instructions on how to clone a repository. Using VS2017 is easiest as it handles authentication but you can also do it via the command line. Don't forget to ensure the cloned repository is configured with your name and CBA email so that these are associated with your commits.
After you clone the code in your computer open the project because otherwise you do not be able to run it. 
(visual Studio 2017)
![image.png](/.attachments/image-06c21268-a38d-4007-9295-6ca77af93bb6.png)
You can change the folder to another but I recommend use one close to the root because of sometime sub folder restriction create problems if the project grow.
Once you define the folder click on Clone button and the process to download will start.

After the process finish the project is not load properly
![image.png](/.attachments/image-0b5f8a69-a37e-4c40-a0c4-a72c948e225f.png)
Select the WebApp.sln file, righ click and select open
![image.png](/.attachments/image-3dbc8150-eadb-48f0-9938-f950b836599a.png)

5. Open a command line console and check if you have the requirements from the step 3, if that is ok go to the folder where to download the copy of the project.
In the sub folder `WebApp\ClientApp` directory run the command `npm install` to download all the packages used by the Angular client. 
In this case would be

![image.png](/.attachments/image-afee34e4-1d24-40f1-a374-3fde50c1caff.png) 

and wait the process finish

6. Add a connection string for your local database to your user secrets file. This step is recommended even If you are just working on the Angular client, as it protects you from changes to the database and allows you to merge any such changes in your own time.
   -     (VS2017)To validate which are you local SQL Server Database go to	
    `View -> SQL Server Object Explorer`
   ![image.png](/.attachments/image-76fd3815-08f5-4ea7-817d-23b6980803a8.png)
   click on add Server (red circle) 
   ![image.png](/.attachments/image-292fd345-30c7-4b80-81f2-c5173dc1d215.png) and click on connect (SQLEXPRESS could be a different in your computer)
 
   -     (VS2017) Open your user secrets file: `Solution Explorer -> Right-click WebApp       project -> Manage User Secrets`
     
  ![image.png](/.attachments/image-2d355a20-fd5a-4d8a-80cf-04977eb91e12.png)
   -     Replace the server Name "(localdb)\\ProjectsV13" with your local Server Name Add the following into your secrets file (this will override the database connection string in `appsettings.json`) and if necessary adjust the server in the connection string as per what you found in the previous step:
![image.png](/.attachments/image-0005cf1b-9e97-4875-bb37-d5d7e051b785.png)
		```
		{
			"ConnectionStrings": {
				"CBA_Database": "Server=(localdb)\\(SQLInstanceName);Initial Catalog=CBAWebAppDb;Integrated Security=True;MultipleActiveResultSets=true;;TrustServerCertificate=True;ApplicationIntent=ReadWrite;MultiSubnetFailover=False;"
			}
		}
		```

Check both files change the Sql Server Name otherwise you can do it manually.

7. Be sure you complete all the sub step because in this we are going to run the project 
  which is going to create a Database.
Before that Clean the Solution, Build and be sure you do not have any error.
If something happen we are able to help you (soon we try to collect more error based on everyone experience to help you and others to solve them).
Now run this project.
	
8. In most of the time from now it is possible the first screen that you see is an error web page. Before to continue we need to be sure you have a local database created and to do that go back to visual studio but do not stop the code and on the SQL Server Object Explorer click on refresh and you will find a new database.
![image.png](/.attachments/image-0300a2e3-b1d8-4b88-8cd7-7647838e2b45.png)
if you are not able to see it wait until you see this error page in a new instance of your default browser.
![image.png](/.attachments/image-9dfa7c3e-8373-4cd6-a2be-eca361b72fb7.png)
and the refresh the on the SQL Server Object Explorer.
right click and select new query.

and run this code

`           UPDATE [CBAWebAppDb].[dbo].[User]
               SET Email = 'guest@guest.com',
                   Password = '084e0343a0486ff05530df6c705c8bb4',
                   OrganisationId = 1
             WHERE id = 1`

Then go back to the browser and press F5, refresh, Ctrl+F5 or Shift+F5 in any order until you see the login page.

### If you are getting any issue during setup , feel free to post issue in Microsoft Teams.       


