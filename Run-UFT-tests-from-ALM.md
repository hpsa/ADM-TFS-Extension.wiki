You run UFT tests saved in ALM by doing the following:

1. In your build, add an additional build step and place the step in the correct place in the build order.
1. In the Task catalogue, select the **Test** tab. A list of all available test tasks is displayed:
   ![](https://github.com/hpsa/ADM-TFS-Extension/blob/master/UFTBuildTask/resources/screenshots/Test_Tasks.PNG)
1. From the Test tab, select the **UFT ALM Execution** task and click **Add**. A new, empty task is added in red as part of your build plan:
   ![](https://github.com/hpsa/ADM-TFS-Extension/blob/master/UFTBuildTask/resources/screenshots/AlmExecution.PNG)
1. Click **Close** to edit your build step.
1. Provide the following information for your task:
    * **Description** (optional): By default, the TFS CI system uses a preset descriptor for the task. Click the Rename button and provide a more meaningful name for your step. 
    * **ALM server:** The ALM server from which to run the test. The ALM server address must be in the format: *http://ALM server name or IP:port/qcbin*. You may also need to connect to ALM using common registration mode. If this is the case, enter the URL format as *http://ALM server name or IP:port/qcbin/start_a.jsp?common=true*.
    * **User name:** The ALM user name to use to access the server. Ensure that the ALM user specified in this task has the correct permissions to open and run the UFT tests.
    For details on permissions, see *[Application Lifecycle Management Administrator Guide](http://alm-help.saas.hpe.com/en/12.53/online_help/Content/alm_ag.htm)*.
    * **Password:** The password for the ALM user specified above. 
    * **Domain:**  The domain in the ALM server where the project containing the tests is stored. 
    * **Project:**  The project containing the tests. 
    * **Test sets:** The test sets to run with this build task. You should provide a full ALM path to these test sets. Each line in this field can contain a test name or folder.
    * **Timeout:**  The amount of time (in seconds) to wait if there is a problem opening or running the test. If the field is left blank, there is no timeout.
    * **Run mode:** The manner of running the test. Options include **Run locally**, **Run remotely**, or **Run on a planned host**.
    * **Testing tool host:**  The address of the host containing the testing tool. 

1. Configure the CI system control options for the step, including:
    * **Enabled:** Specify whether the step should be run as part of this build
    * **Continue on error:** Instructs the CI system to stop or continue the build if there is an error on this step.
    * **Always run:** Instructs the CI system to always run this step

1. Run the build step. When the build runs, the test runs as a build task with the specified settings.

    If you manually stop the build from the TFS server, the UFT process remains in use and you are unable to continue running the test by connecting to ALM. To fix this, manually stop the **UFT.exe** and **UFTRemoteAgent.exe** process and resume the build from the TFS server.
1. View the test results. UFT automatically saves a link to the run results on ALM as an artifact with the build. View this link on the <b>Summary</b> tab of the run results. 
For example:
![](https://github.com/hpsa/ADM-TFS-Extension/blob/master/UFTBuildTask/resources/screenshots/run-results-summary.png)
