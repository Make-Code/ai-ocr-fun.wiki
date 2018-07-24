# Introduction

This is part of a fun Make-Plus-Code course to learn artificial intelligence (AI), where you will learn to create a neural network (NN) for simple optical character recognition (OCR).

# Step 0: Bill of Materials (BOM)

Procure the following parts:

1. CanaKit Raspberry Pi 3 Model B+ Complete Starter Kit (32 GB EVO+, Premium Black Case) [approx $80]: https://www.canakit.com/raspberry-pi-3-model-b-plus-starter-kit.html

2. Raspberry Pi Camera - 8 Megapixel (V2) Camera [approx $30]: https://www.canakit.com/raspberry-pi-camera-v2-8mp.html

3. Command Strips for attaching Rasp Pi to Box [approx $6]: https://www.staples.com/Command-Small-Picture-Hanging-Strips-White-4-Pack/product_564089

4. Staples File Storage Crate [approx $10]: https://www.staples.com/Staples-File-Storage-Crates-Letter-or-Legal-Size-Hanging-Files-0261STFR-06/product_498606

5. Staples 8.5 in x 11 in dry erase board [approx $12]: https://www.staples.com/Quartet-Dry-Erase-Board-8-5-x-11-Assorted-Color-Frame-Shorty-Marker-Included-85114-BL/product_220487

6. USB Keyboard and Mouse [approx $20]

7. HDMI Cable and Monitor [approx $100]

Total: approx US $260

# Step 1: Setup the hardware

We will skip the software setup for Raspberry Pi. We were able to use the VNC feature to use a regular laptop to work on the Pi without using a dedicated monitor, mouse, and keyboard after initial setup using an existing TV as the display.

Once the software is setup (or before) assemble kit with camera and attach to the crate as shown below. The Pi is attached using command strips; the whiteboard is just held against the case wall for easy removal, writing and erasing. Note that I used a test camera program to gauge the field of view and drew a rectangle within the field of view on the whiteboard.

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/88071084@N00/43555121012/in/album-72157699398710985/" title="IMG_6835"><img src="https://farm1.staticflickr.com/915/43555121012_6524e673dc_z.jpg" width="640" height="479" alt="IMG_6835"></a>
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/88071084@N00/43602310441/in/album-72157699398710985/" title="IMG_6834"><img src="https://farm1.staticflickr.com/931/43602310441_2e00a695b5_z.jpg" width="640" height="533" alt="IMG_6834"></a>
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/88071084@N00/43555121742/in/album-72157699398710985/" title="IMG_6833"><img src="https://farm1.staticflickr.com/854/43555121742_4f58a5d59a_z.jpg" width="640" height="640" alt="IMG_6833"></a>
