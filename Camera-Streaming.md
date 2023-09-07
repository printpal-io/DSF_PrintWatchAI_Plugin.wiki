## Camera Streaming
The AI plugin sources the stream from any camera that streams to an IP. The streamer must output the current frame at an HTTP endpoint that the AI plugin can grab every time an analysis is being run on the current view of the printer. 

The simplest and the easiest way to setup the camera stream on Duet3D printers is to use the [Motion Webcam Server Plugin](https://plugins.duet3d.com/plugins/MotionWebcamServerPlugin.html)

Alternatively, the following two streamers are also simple and easy to use:
* [uStreamer](https://github.com/pikvm/ustreamer)
* [MJPG Streamer](https://github.com/jacksonliam/mjpg-streamer)

Once you have the webcam streamer live and working, locate the HTTP endpoint at which the static current frame can be retrieved from. For Motion, this will be in the format of:

`http://<ip_address>:<port>/<camera_number>/current`

If using a standard configuration with 1 camera, this will be:

`http://localhost:8081/0/current`

If you are viewing DWC in a browser on a separate machine, the above HTTP endpoint will not work for previewing the current frame since the `localhost` tells the HTTP request to look for a server on your host PC, not the IP of the SBC. 

Replace `localhost` with the IP address of the SBC to preview the current frame from a different machine.
