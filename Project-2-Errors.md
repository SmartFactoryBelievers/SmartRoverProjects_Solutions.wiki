**Error:** Channel already in use.

`Project 2.py:33: Runtimewarning: This channel is already in use, continuing anyway. Use GPIO.setwarnings(FALSE) to disable warnings.`    
`GPIO.setup(LED_Pin, GPIO.OUT, initial=GPIO.LOW) #Output pin, start off`

This error usually occurs if the code has already been run once and left the pin in a different state, it normally goes away if the project code is stopped and then reset. The error itself should not prevent the code itself from running

* Step 1: Add GPIO.setwarnings(False) before line 32 to prevent the error from showing
* Step 2: Try re-running the code, ensuring the code has run fully before re-trying
