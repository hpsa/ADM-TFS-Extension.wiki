You can run UFT tests saved in ALM by doing the following:

**NOTE:** You must set the environment configuration for the application being tested before this task. For details, see [Configure the application environment for an ALM Test Lab step](https://github.com/hpsa/ADM-TFS-Extension/wiki/Configure-the-application-environment-for-an-ALM-Test-using-Lab-Management).

1. In your build, add an additional build step and place the step in the correct place in the build order.
1. In the Task catalogue, select the **Test** tab. A list of all available test tasks is displayed:
   ![](https://github.com/hpsa/ADM-TFS-Extension/blob/master/UFTBuildTask/resources/screenshots/Test_Tasks.PNG)
1. From the Test tab, select the **UFT ALM Lab Management** task and click **Add**. A new, empty task is added in red as part of your build plan:
   ![](https://github.com/hpsa/ADM-TFS-Extension/blob/master/UFTBuildTask/resources/screenshots/screen2.png)
1. Provide the following information for your task:
    * **General ALM credential information:**  The general information for the tests, including the ALM server information, and the Test Lab identification information. You may also need to connect to ALM using common registration mode. If this is the case, enter the URL format as *http://ALM server name or IP:port/qcbin/start_a.jsp?common=true*.
    * **CDA provisioning information:**  The details for CDA provisioning on the ALM server. For details, see your ALM Lab Management documentation. 
    For details on an individual option, click the Information bubble next to the option.

1. Configure the CI system control options for the step, including:
    * **Enabled:** Specify whether the step should be run as part of this build
    * **Continue on error:** Instructs the CI system to stop or continue the build if there is an error on this step.
    * **Always run:** Instructs the CI system to always run this step

1. Run the build step. When the build runs, the test runs as a build task with the specified settings.
1. View the test results. UFT automatically saves a link to the run results on ALM as an artifact with the build. View this link on the <b>Summary</b> tab of the run results. 
For example:
![](https://github.com/hpsa/ADM-TFS-Extension/blob/master/UFTBuildTask/resources/screenshots/run-results-summary.png)