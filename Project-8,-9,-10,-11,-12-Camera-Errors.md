**Error:** Errors related to the camera for Projects 8, 9, 10, 11, and 12.

`picamera.exc.PiCameraMMALError: Failed to enable connection: Out of resources. `

You may also see errors alluded to lines of code not present in the project code. This is because the error is occuring within the code of the picamera library, which is imported via the following code in the projects:

`from picamera import PiCamera`

Steps to fix issue:

* Step 0: Open Terminal on your Raspberry Pi desktop, either in the top menu bar or by using Menu > Accessories > Terminal
* Step 1: In the command line of Terminal, type the command “sudo systemctl list-unit-files” and hit enter to run
* Step 2: Look for "ft-test3.service" - clicking enter will continue you down the list
* Step 3: If Enabled, type the command “sudo systemctl disable ft-test.3 service” and hit enter to run
* Step 4: Then type the command “sudo systemctl disable ft-test.3 service” and hit enter to run

