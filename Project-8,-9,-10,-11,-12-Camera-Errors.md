**Error:** Errors related to the camera for Projects 8, 9, 10, 11, and 12.

`picamera.exc.PiCameraMMALError: Failed to enable connection: Out of resources. `

You may also see errors alluded to lines of code not present in the project code. This is because the error is occuring within the code of the picamera library, which is imported via the following code in the projects:

`from picamera import PiCamera`

Steps to fix issue:

* Step 1: Open command line and run “sudo systemctl list-unit-files”
* Step 2: Look for "ft-test3.service" – clicking enter will continue you down the list
* Step 3: If Enabled, run command “sudo systemctl disable ft-test.3 service”
* Step 4: Run command “sudo reboot”
