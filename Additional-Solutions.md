Welcome to the SmartRoverProjects_Solutions wiki!



***

**Camera Errors**

**Error:** picamera.exc.PiCameraMMALError: Failed to enable connection: Out of resources. 

Steps to fix issue:

Step 1: Open command line and run “sudo systemctl list-unit-files”
Step 2: Look for "ft-test3.service" – clicking enter will continue you down the list
Step 3: If Enabled, run command “sudo systemctl disable ft-test.3 service”
Step 4: Run command “sudo reboot”
