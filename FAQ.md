## Why does my framerate drop while there are no big changes in the image?
This one is a bit un-intuitive and one needs to understand how the video pipeline works in more detail. This is a simplified view, to illustrate the relevant parts.


```
Camera (@30FPS) -> Queue -> Encoder -> Transmitter -> (NETWORK) -> Receiver -> Decoder -> Display(@60FPS)
```

The camera feeds images with 30FPS into the Queue, the Queue is leaky, meaning it keeps only the latest 10 (for example) frames and drops all older ones. The encoder encodes as fast as it can and pushes UDP packets out via UDP transmitter. The Receiver decodes the incoming frames and displays them, priority being the newest image being displayed as fast as possible.

Now there are a couple things to keep in mind:
* The displayed framerate is the amount of frames being RENDERED per second, not the amount of actually received frames
* Video is processes in "real-time", this wording is wrong, as there is nothing "real-time" in computing, nothing is instantaneous, best case it feels to us like it was
* Encoding times vary - the less change there is from frame to frame, the faster the encoder can encode (this is not true for every encoder, but is true for the h264 encoder on the RPi Zero)

There are now 2 extreme scenarios

### Scenario 1
The image is basically static, not much changes between images.

The queue never gets bigger than 3 images, because the encoder can push out new images very quickly, we can also define this as a latency of 3 frames: While the receiver displays a frame, there are 3 newer frames in the queue ready to be encoded and transmitted. The transmitter has no synchronisation, so it pushes packets out as fast as it can, resulting in a high burst of images, so multiple images arrive at the receiver in a short period of time, faster than they can be displayed: We display with 60 FPS, when frames arrive with 180 FPS, only every 3 arriving frame will be displayed, resulting in 2/3 frames being dropped.

### Scenario 1
The image is changing constantly, there is lots of movement.

The encoder takes a longer time to encode each frame, the queue grows to its maximum of 10 - this results in a latency of 10 frames: While the receiver displays a frame, there are 10 newer frames in the queue ready to be processed. This now on the other hand results in a lower rate of burst, the images arriving in a more processable amount, so the receiver can display them without having to throw any of them away, simply because there is no newer one to be displayed, this now results in a higher video frame-rate - since more of the received images can be rendered.

And this is where the un-intuitivitness comes in: More movement in the image, resulting in higher frame-rate, but as we just saw, that's not the full truth - it is higher frame-rate AND a lower latency.