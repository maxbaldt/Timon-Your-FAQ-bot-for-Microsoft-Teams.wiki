## PVA Bonus Tips - Collaborate with Others and Export ##
  
### Collaborate with others in Power Virtual Agent ###
  
Invite colleagues and share responsibility for different topics. Invited colleagues can contribute to all topics but can NOT delete Timon (Copilot). Flows that the Copilot uses (in Power Automate) cannot be edited by invited people directly, edit rights to flows needs to be shared separately.
Read more on this link:  https://aka.ms/PVA/Multiuser 👩💻👨💻👩💻👨  
  

### Export? What if we make great edits to our Timon (Copilot) and want to share?" ###

Glad you asked 😉! Of course, you can! Just as you imported Timon with this guide, you can also export your job to share with others. Great video on importing and exporting found here: 
[Export and import robots using solutions (preview)](https://docs.microsoft.com/en-us/power-virtual-agents/authoring-export-import-bots)  
  
**To EXPORT your Timon (Copilot)**  
In Power Apps, first create a new solution (in the same environment "environment" as your Timon/Copilot exists!) Then add the existing chat Copilot (make sure you are in the right environment).  
    [[/images/A1.1.jpg]]  
**Choose a Display name – Add Publisher** (If first time, click +Publisher in the drop-down to create a new one). **Edit or leave Version as is.** Click **More options. Leave Configuration page blank** (unless pro user who creates configuration pages). Add a description.  
Unmanaged = solution can be imported to any tenant. Just like Timon. Now hit **CREATE**.  
  
**Add existing Copilot** to the solution.
    [[/images/A1.2.jpg]]  
**Choose** Timon or Your Copilot's Name and **Add**.  
  
**Final Step ahead! Almost there.**  
  

**Avoid common mistakes when exporting!**  
  
A common mistake when exporting is to forget about including any "connection references" the Copilot has (like Teams and Office 365 for Timon). __If__ you have connections, these __must be__ included in your Power Apps solution!  
    [[/images/A1.3.jpg]]  
Add all available connection references. That's it! Now you can export your Timon for others to import in other tenants.    
    [[/images/A1.4.jpg]]  
Now just **Export**📦 to get a zip-file 🎁 with all your hard work!  
  
[[/images/A1.5.jpg]]  
  
**Jedi update May 4th, 2021:**  
This (import/export) can now also be done in the Power Apps Teams app straight in Teams!
It's similar but easier. Try it. You’ll get it. 

🌠#MayThe4thBeWithYou 🌠 
