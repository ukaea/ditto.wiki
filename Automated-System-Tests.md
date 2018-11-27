Running the Automated System Tests
------------------------------

A framework has been created in order to run full automated system tests on the ditto system. These can be run in PyCharm by right-clicking on the systemTests/test-scenarios folder and selecting `Run 'pytest in test-scenarios'`

Alteratively these can be run through the command line by following these steps:

* `vagrant ssh` into the development machine as in [Setting up a Development Environment](DevEnvSetUp)
* `mkdir /usr/tmp/data` (if there is not already a /usr/tmp/data folder)
* `cd systemTests`
* `source venv/bin/activate` to activate the python virtual environment (this gives us access to pytest)
* `pytest test-scenarios` - this runs pytest in the selected directory

Test Structure
--------------

The test framework can be found in ditto/systemTests. The individual test files are found in the test-scenarios folder and have a "test_" prefix in their names. The tests follow a Given/When/Then structure:

* Given steps set up the environment/required files etc for the test
* When steps cause the action/feature that is being tested
* Then steps assess the consequences of the action

A good explanation of this approach can be found [here](http://pythontesting.net/strategy/given-when-then-2/). Asserts can be included in every level but may be typically most frequent in then steps.

An example test file from the gridftp_acl_plugin repo demonstrates this structure. The class inherits from the BaseSystemTest class in the context<span>.</span>py file. The method must have the "test_" prefix in order to be detected by pytest:

    class GridftpRun(context.BaseSystemTest):
        def test_Gridftp_basic_setup_runs(self):
            self.given.simple_test_file_is_setup()
            self.given.gridftp_basic_server().is_running()

            self.when.target_folder_listed('/')
            self.when.simple_file_is_copied()

            self.then.simple_test_file_is_transferred()
            self.then.contents_of_copied_file_unchanged()

As seen here, separating out the given, when and then steps into different files and giving the methods appropriate names, the tests can read almost in normal language. The contents of the various steps are in corresponding files in the given, when and then folders. These are linked to the test class via the inheritance from context<span>.</span>py
