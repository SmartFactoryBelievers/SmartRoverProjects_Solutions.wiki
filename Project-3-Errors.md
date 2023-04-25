**Error:** Project 3 will not run.

Steps to solve this error:

* Step 1: Ensure you have replaced the ?? on lines 61 and 62
* Step 2: Ensure you have uncommented the lines by removing the leading #
* Step 3: Your code should read as follows:

`def output_pin_off(Out_Pin, Delay):`    
  `sleep(Delay) #wait the Delay`    
  `GPIO.output(Out_Pin, GPIO.LOW) #turn the Out_Pin off`
  

