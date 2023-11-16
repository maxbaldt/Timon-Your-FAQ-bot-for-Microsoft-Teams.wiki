How to add an Azure OpenAi Deployment to Timon 🚀

### Requirements
To create an Azure OpenAI Instance you will need:
 - Access to Azure OpenAI
 - A Subscription in Microsoft Azure
 - Access to a PVA Premium License (Erik to the rescue)

 Still interested? Let's go! ✅


 ### Create Azure OpenAI Deployment

 1. Go to [portal.azure.com](https://portal.azure.com) and search for Azure OpenAI:

 [[/images/AI/SearchAzureOpenAI.png]]  

 2. Create a new Azure OpenAI Service:

  [[/images/AI/AzureAIService1.png]]  

  [[/images/AI/AzureAIServiceBasics.png]]  

3. Hit Next, Next, Create:

  [[/images/AI/AzureAIServiceNetwork.png]]

  [[/images/AI/AzureAIServiceTags.png]]

  [[/images/AI/AzureAIServicecreatefinal.png]]

4. After successful deployment Go To Resource:

  [[/images/AI/deployment_complete.png]]

5. In your new resource, click 'Model deployments' and click on 'Manage Deployments':

  [[/images/AI/ModelDeployments.png]]

Now you've made it to Azure OpenAI Studio ☁️ !!!

6. Create a new Deployment:

  [[/images/AI/AzAIStudio_CreateDeployment.png]]

Choose one of the GPT models, in our Example GPT-3.5 is the latest (If you have 4.x, use it!)
Give it a name - TimonAI might be a good fit!

  [[/images/AI/AzAIStudio_DeploymentProps.png]]

7.  Ok, now, since we have the deployment, let's open it in the Playground - from there we will fetch some data! Get a pen and a sheet of paper to note some things!

  [[/images/AI/AzAiStudio_OpeninPlayground.png]]

8. Click View Code in the Playground:

  [[/images/AI/AzAiStudio_PG_viewcode.png]]

  !! Now note the Endpoint and the Key displayed underneath the code. Store it somewhere, so we can use it later. (Loop, OneNote, Notepad, whatever...)

9. Now open the [Copilot Studio](https://web.powerva.microsoft.com/).

10. Make sure, you're in the right Environment:

[[/images/Guide2.1.jpg]] 

11. From your Timon Copilot, open the Ai Topic,

  [[/images/AI/CopilotStudio_AItopic.png]]

12. and Open the AI Flow in the topic:

  [[/images/AI/CopilotStudio_FlowfromTopic.png]]

13. Edit the flow:

  [[/images/AI/CopilotStudio_Editbuttonflow.png]]

14. Now find the Step: "Initialize variable API Key" and enter your API Key you noted in Step 8.

  [[/images/AI/Flow_AddAPIKEY.png]]

15. Finally, add the URI to your Azure OpenAI Resource you noted in Step 8 to the Step 'HTTPPost' in the Flow (you can just replace the hostname, as marked in the screenshot)

  [[/images/AI/Flow_OpenAIURL.png]]

16. Save your Flow!

  [[/images/AI/Flow_save.png]]

17. Go back to your Copilot Studio (a Tab should still be open) and Publish your Copilot:

  [[/images/AI/CopilotStudio_publish.png]]

18. CONGRATIULATIONS! YOU NOW ENABLED THE AI INTEGRATION WITH TIMON!!!!
