These are the three different approaches I'm currently thinking of : 

1. Patch the main executable

* Change URL(s) to point to our server(s).
* Bypass security / "open up" the device by returning success for all calls that check userid and password.

>The main executable is organized as a "kitchen-sink." It is monolithic. All the interaction with the camera is controlled / orchestrated from within this executable.
> 
> Find all the "undesirable" functionality and bend it to "my" will.

2. Replace the "main" executable with "my" code.

3. Do "nothing" to the camera. Implement the environment(network) the camera is expecting to see.
 