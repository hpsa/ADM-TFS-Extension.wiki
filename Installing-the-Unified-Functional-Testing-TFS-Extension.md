Before you can run UFT tests as part of your build on a TFS CI system, you have to install the Extension on your TFS server and configure the agent.

**NOTE:** 
* You must have Administrator privileges to install the Extension.
* To use the UFT TFS Extension, you must use the TFS Agent in UI mode by double-clicking it to start the agent. Ensure that you set this option in the **config.cmd** script.
* In case of updating the extension, make sure to update also the content of the UFTWorking\bin folder. Also before running any task, clean up the agent’s **_work/_tasks** folder.  

1. Install UFT on the TFS agent machine.
1. [Download the TFS extension files](https://github.com/hpsa/ADM-TFS-Extension/tree/master/installation), including the UFT.zip file, .vsix file, and the unpack.ps1 script: . You can also find the TFS Extension in the TFS Marketplace, with the name **Unified Functional Testing**.
1. Run the **unpack** Powershell script. This unpacks the necessary files for the extension and UFT agent to run and sets the system environmental variables appropriately.
1. From the main Start Page of the server, in the toolbar, click the **Browse Store** button  and select Browse TFS Extensions. The Team Foundation Server Extensions page opens.
1. At the bottom of the page, in the Manage Extensions box, click the **Manage Extensions** button. The Manage Extensions page opens.
1. In the Manage Extensions page, click the **Upload New Extension** button. Then, in the dialog, navigate to the director where the **.vsix** file you download is saved.
1. Select the **.vsix** file you downloaded and click **Upload**.
1. In the Install new extension dialog box, click **OK** again. The TFS server pauses for a few moments while uploading and installing the extension.
1. In the list of installed extensions, mouse over on the uploaded extension and click the **Install** button to install the extension.
1. In the window that opens, select which collections for which the extension is used.

The Application Automation Tools Extension extension is now displayed a valid extension for the server and can be used to run UFT tests.
