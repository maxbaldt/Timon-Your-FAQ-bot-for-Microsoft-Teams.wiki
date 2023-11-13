
## 🚀 To deploy Timon, you will need:
-	To be able to create new team **OR** already own a team in Microsoft Teams 
-	Access to [**Power Virtual Agents**](https://docs.microsoft.com/en-us/power-virtual-agents/teams/fundamentals-what-is-power-virtual-agents-teams) in Teams, an app for creating Copilots in Teams ([🔗 Open in Teams](https://aka.ms/PVAForTeams))
-	Access to [**App Studio**](https://docs.microsoft.com/en-us/power-virtual-agents/teams/fundamentals-what-is-power-virtual-agents-teams), an app for creating and editing Teams Apps within Teams ([🔗 Open in Teams](https://aka.ms/InstallTeamsAppStudio))
-	Recommended: Have [Upload custom apps](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/build-and-test/prepare-your-o365-tenant#enable-custom-teams-apps-and-turn-on-custom-app-uploading) enabled for you. Needed at end, so you can start without it. 
It enables quick private testing of the end-user app experience in Teams. 
_PS. It can take up to 24 hours for the upload custom apps option to appear in Teams after it has been enabled by a Teams administrator. So wait at least that long before getting angry and smashing your computer._ 😉

-	Finally, for the [final step](https://github.com/Erithano/Timon-Your-FAQ-bot-for-Microsoft-Teams/wiki/Deployment-Guide#step-6---pin-timon-to-the-left-rail-in-teams-for-everyone) in the Deployment Guide, you will need a **Teams Administrator** or **Global Admin** with access to the [Teams Admin Center](https://admin.teams.microsoft.com) in order to pin Timon to everyone in your organization.


 
 
Already have the above ⬆️? Nice. Let's move on then. 

## 👍 Good to know before you deploy:
### • Technology
Timon is built using **Power Virtual Agents** ("PVA") and **Power Automate**. Both are low-code/no-code Microsoft solutions that make app and Copilot development accessible to everyone. 

Once deployed to your own environment, you can easily edit Timon's knowledge and capabilities in PVA. You're also able to rebrand/rename Timon in App Studio.  

### • Licensing
Timon was created with the **Power Virtual Agents in Teams** plan (included in most Microsoft/Office 365 subscriptions) in mind. Deploying Timon out-of-the-box should come at no extra cost to your organization.

**To keep it short**: if you are an employee of any regular business or organization, then you **most likely** have access to this offering and can use and deploy Timon to your organization for free. 


###### 💡 For more details, we recommend looking at the [official licensing documentation](https://docs.microsoft.com/en-us/power-virtual-agents/requirements-licensing-subscriptions#power-virtual-agents-for-microsoft-teams-plan) provided by Microsoft. 


### • Multilingual deployment
Timon is available in [multiple languages](https://github.com/Erithano/Timon-Your-FAQ-bot-for-Microsoft-Teams/tree/main/languages)!

PVA currently only supports one language per Copilot. Each language is therefore its own Copilot.

#### ❗ **IMPORTANT** ❗ 
To avoid bugs and many future headaches, it is **HIGHLY** recommended that you create **ONE TEAM** per **LANGUAGE**. 

###### 💡 The team is just a place for Timon to "exist" - this is the back-end environment where the Copilot information, power automate flows and knowledge database are stored. Copilots interaction scope is not limited to this specific team.  In other words, Timon can interact with other teams, team channels and users. 

### • Development
This is a **passion project** developed and supported by many Microsoft employees all over the world. Hundreds of hours have gone into creating the Copilot, translating the content and adjusting it to the "Power Virtual Agents for Teams" plan.

🤍 **Created by:**
Erik Olsson (eriko@microsoft.com)

🤍 **Supported by:**
Patricia Zemer, Max Baldt, and many, many others...

### • Reminder
Timon is **not** an official Microsoft template. All work is provided "as is" with the hope of joy and appreciation of the recipient.

The Timon template comes without any support or warranties.


