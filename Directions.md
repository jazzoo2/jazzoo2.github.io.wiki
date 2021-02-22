# Directions
These are the approaches I'm currently working on. 

## Patch the main executable
The main executable is organized as a "kitchen-sink." It is monolithic. All the interaction with the camera is controlled / orchestrated from within this executable.

Find all the "undesirable" functionality and bend it to "my" will.

### Change URL(s) to point to our server(s).
Server names are _mostly_ hard-coded **and** in "plain-text".  This is a simple change that can be done using a hex-editor to make the change followed by using diff to create a patch file.

### Bypass security 
"Open up" the device by returning success for all calls that check security. Simple change implemented as above; however, this requires looking for all the places in the code where _authentication_ is taking place and changing the machine code to return which ever "success" the calling code expects.   

## Replace the "main" executable with "my" code.

## Do "nothing" to the camera. 
Implement the environment(network+services) the camera is expecting to see.
 