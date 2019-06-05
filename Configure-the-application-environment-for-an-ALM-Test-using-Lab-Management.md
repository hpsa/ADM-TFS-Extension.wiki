If you are running UFT tests saved in ALM, as part of a test set or build verification suite from the Test Lab module in ALM, you must prepare the environment configuration for the test before running the test from the Test Lab as a build step.

To set the configuration, do the following:

1. In your build, add an additional build step and place the step in the correct place in the build order.
1. In the Task catalogue, select the **Test** tab. A list of all available test tasks is displayed:
   ![](https://github.com/hpsa/ADM-TFS-Extension/blob/master/UFTBuildTask/resources/screenshots/Test_Tasks.PNG)
1. From the Test tab, select the **UFT ALM Lab Management Environment** preparation task and click **Add**. A new, empty task is added in red as part of your build plan:
   ![](https://github.com/hpsa/ADM-TFS-Extension/blob/master/UFTBuildTask/resources/screenshots/Prep.PNG)
1. Click **Close** to edit your build step.
1. Provide the following information for your task:
    * **Description** (optional):  By default, the TFS CI system uses a preset descriptor for the task. Click the **Rename** button  and provide a more meaningful name for your step. 
    * **ALM server:** The ALM server from which to run the test. The ALM server address must be in the format: *http://ALM server name or IP:port/qcbin*. You may also need to connect to ALM using common registration mode. If this is the case, enter the URL format as http://ALM server name or IP:port/qcbin/start_a.jsp?common=true.
    * **User name:**  The ALM user name to use to access the server. Ensure that the ALM user specified in this task has the correct permissions to open and run the UFT tests.
For details on permissions, see the *[Application Lifecycle Management Administrator Guide](http://alm-help.saas.hpe.com/en/12.53/online_help/Content/alm_ag.htm)*.
    * **Password:**  The password for the ALM user specified above. 
    * **Domain:**  The domain in the ALM server where the project containing the tests is stored. 
    * **Project:**  The project containing the tests. 

1. Expand the **Advanced** settings and specify one of the following:
    * **Create a new configuration named:**  Enter a name for the configuration. If you select this option, enter the values in the specified fields.
    * **Use an existing configuration ID:**  Enter the ID of your AUT Environment configuration in ALM. 

    For details on the available options, click the question icon to the next of the option.

1. Expand the Parameters section and enter the AUT Environment parameters you want to update for the configuration. You are limited to 10 parameters for this task. If your test sets include more than 10 parameters, add another step.

   **NOTE:** You must individually (one-by-one) select each parameter and specify the parameter details. Not selecting or providing a parameter value for any parameter will cause the specified parameters to not be used.

1. Configure the CI system control options for the step, including:
    * **Enabled:** Specify whether the step should be run as part of this build
    * **Continue on error:** Instructs the CI system to stop or continue the build if there is an error on this step.
    * **Always run:** Instructs the CI system to always run this step

This configuration will be used as a build step in the appropriate place. 
