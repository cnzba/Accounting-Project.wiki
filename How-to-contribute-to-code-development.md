**To contribute to the code development of the project, please follow the steps:**

1. Setup local development environment. Refer to [Software setup](https://cbanewzealand.visualstudio.com/Accounting%20Software/_wiki/wikis/Accounting-Software.wiki/4/Software-setup).
2. Go to the Board tab to view story. Pick story with **Ready for Dev** tag. Assign it to your name and move it to **In Development** tab.
3. Update your code from visual studio for **develop** branch.
   - In Team explorer click on pull in sync tab.   
   - You can review following link.
[https://docs.microsoft.com/en-us/azure/devops/repos/git/pulling?view=azure-devops&tabs=visual-studio]()
4. Create a new branch from Visual Studio. 
Name the new branch as the format of "Story#_StorySubject". For example, if you work on the user story "118 Invoice Number Format", you can name the new branch as "Story118_Invoice_Number_Format".

  ![image](https://github.com/cnzba/Accounting-Project/wiki/images/Commit_changes.PNG)
 
  - Your active branch will be displayed in right bottom corner (Highlighted in yellow):
  ![Current_branch.PNG](/.attachments/Current_branch-99d2e038-68cd-4ba9-a1d5-31ef3111e74c.PNG)
  - You can switch to different branches from here.
5. Once you are done with changes you can commit your local changes to the created new branch.
   - Make sure you give a proper comment regardrding your commit.

     ![Commit_changes.PNG](/.attachments/Commit_changes-1b0a9f1f-72bc-41f9-aeb2-71e6286fb0b6.PNG)
6. Click on sync to make the changes available to others.

    ![Sync.PNG](/.attachments/Sync-2a79a7a7-b992-486c-86cb-dfb8bceceaf9.PNG)
- It will ask you to enter password for your Azure account:

  ![Sync_1.PNG](/.attachments/Sync_1-731faf8d-8ee6-4d31-a444-333f72c48368.PNG)

7. Run following command in cmd. 
`npm run build -- --prod`

   ![npm.PNG](/.attachments/npm-9c834462-6aac-4d12-adf2-b95d36f540ac.PNG)

8. Create a pull request from Azure DeveOps for code review.

   ![image.png](/.attachments/image-444e33d9-dadf-4655-b7cb-22ac1a9a211d.png)
- If there are conflict then you can review following link to resolve it.
  - [https://github.com/AgileVentures/MetPlus_PETS/wiki/Resolving-Pull-Request-merge-conflicts]()
  - [https://marketplace.visualstudio.com/items?itemName=ms-devlabs.conflicts-tab&ssr=false#overview]() 
**Note:** Do not need to download software just follow the steps.
9. Move your user story to code review tab on boards to let the reviewers know about it.
  
   ![Code_Review_!.PNG](/.attachments/Code_Review_!-95cbd439-3aa1-4639-bf69-13dcdb749c37.PNG)
- Update the code based on the reviewers comment and commit it to the same branch and let inform to reviewer again.

10. Once the code reviewer will approve it click on complete the button on the top right corner to merge it to the develop branch.

    ![Pull-request.png](/.attachments/Pull-request-5c971125-1c0b-4348-ba8b-ad1817cc0067.png)

11. Once the merging is completed go to the **Pipelines** tab and let it to complete the process.

    ![pipeline.PNG](/.attachments/pipeline-1491b067-99eb-4ea1-8ac5-3eda544b5c94.PNG)
- After successfully build of pipelines you can check the update of code on a test site.
https://cbanewzealand.visualstudio.com/Accounting%20Software/_wiki/wikis/Accounting-Software.wiki/9/Test-Environment
- If there are errors in Piplines, review the following link:
 [https://docs.microsoft.com/en-us/azure/devops/pipelines/troubleshooting?view=azure-devops]()
- Please do post in Teams if you wish to  **restart Azure Devops server**.
- If you are still not able to resolve your issue,you can post issue in Microsoft teams.
12. Once the build runs successfully, move your user story to **In Testing** tab on Boards.
13. Remember to test not only in Chrome but also in IE or Edge to be sure the history / bug works

