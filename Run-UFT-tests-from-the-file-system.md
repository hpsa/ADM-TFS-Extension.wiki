You can run UFT tests stored on the file system, doing the following:

1. In your build, add an additional build step and place the step in the correct place in the build order.
1. In the Task catalogue, select the **Test** tab. A list of all available test tasks is displayed:
   ![](https://github.com/hpsa/ADM-TFS-Extension/blob/master/UFTBuildTask/resources/screenshots/Test_Tasks.PNG)
1. From the Test tab, select the **UFT File system Execution** task and click **Add**. A new, empty task is added in red as part of your build plan:
   ![](https://github.com/hpsa/ADM-TFS-Extension/blob/master/UFTBuildTask/resources/screenshots/fs.PNG)
1. Click **Close** to edit your build step.
1. Provide the following information for your build step:  
    * **Description**: By default, the TFS CI system uses a preset descriptor for the task. Click the **Rename** button  and provide a more meaningful name for your step. 
    * **Tests:** The test, test batch file, or folder containing the tests to run. For multiple tests, the test path or test name should be separated by a comma.
    * **Timeout:** The amount of time (in seconds) to wait if there is a problem opening or running a test. If the field is left blank, there is no timeout.  

    <b>Tip:</b> Alternately, indicate a batch file that contains a list of tests and their parameters. Specify multiple tests, or the same test several times with different parameters each time.  
    The batch file should have an **.mtbx** extension and use the following syntax:  
`    <Mtbx>
        <Test name="test1" path="c:\tests\APITest1">
        <Parameter name="A" value="abc" type="string"/>
         ….
        </Test>
        <Test name="test2" path="c:\tests\test2">
            <Parameter name="p1" value="123" type="int"/>
            <Parameter name="p4" value="123.4" type="float"/>
        ….
        </Test>
    </Mtbx>`
 
1. From the **Utility** tab, add an additional **Copy/Publish Artifact** step and specify the options for this step.
1. Configure the CI system control options for the step, including:
    * **Enabled:** Specify whether the step should be run as part of this build
    * **Continue on error:** Instructs the CI system to stop or continue the build if there is an error on this step.
    * **Always run:** Instructs the CI system to always run this step

1. View the test results. After a test run, UFT automatically saves the run results as an artifact with the build. Navigate to the build artifacts specified in the Copy/Publish Artifact step and locate the **results.html** file to view the test results.

