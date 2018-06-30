# `mjpeg_streamer` 
- [github](https://github.com/jacksonliam/mjpg-streamer)
- compiled program which creates simple web interface
  - with the streamed image output
  - with multiple image displaying ways
    - the best would be probably the javascript 

- multiple input and output libraries
  - `input_file.so` read jpeg image from filesystem
  - `input_opencv.so` read from compatible opencv stream (webcam = yes, raspicam = no), possibly apply precompiled opencv filter
  - `input_raspicam.so` read directly from raspicam (using raspistill mmal implementation)
  - `output_http.so` create web stream

