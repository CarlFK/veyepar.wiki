Veyepar is not a traditional NLE, it is hardly an editor at all.  It collects data from  [Voctomix](https://github.com/voc/voctomix) cutlist.log and provides a web interface to confirm/adjust the start and end times and create a cut list for the [MLT](https://github.com/mltframework/mlt) encoder process.  There isn't a UI for fixing edge cases, but there is a provision to work with https://shotcut.org  

To fix videos in post
Veyepar uses 

I hope you can also figure out ShotCut as that's what I use for encoding, and you won't have access to the 30+gig of source files.
but you will have access to what I think are called proxy files: low quality encodes that you can pull down quickly and use to create a cultist that I can use against the originals.

https://shotcut.org  download.

Hope you are on linux, or maybe mac, or maybe WSL so you can run this:

   wget https://veyepar.nextdayvideo.com/main/episode_assets/14839/How_to_Write_Pytest_Plugins.sh
   chmod u+x How_to_Write_Pytest_Plugins.sh
   ./How_to_Write_Pytest_Plugins.sh

   shotcut veyepar.ndv.cdn.nextdayvideo.com/veyepar/pyohio/pyohio_2019/mlt/How_to_Write_Pytest_Plugins.mlt
 
  tree veyepar.ndv.cdn.nextdayvideo.com/

carl@twist:~/temp$ tree veyepar.ndv.cdn.nextdayvideo.com/veyepar.ndv.cdn.nextdayvideo.com/
└── veyepar
    └── pyohio
        └── pyohio_2019
            ├── assets
            │   └── credits
            │       └── ndv-169.png
            ├── dv -> web
            ├── mlt
            │   └── How_to_Write_Pytest_Plugins.mlt
            ├── titles
            │   ├── How_to_Write_Pytest_Plugins.png
            │   └── How_to_Write_Pytest_Plugins.svg
            └── web
                └── cartoon2
                    └── 2019-07-27
                        ├── 11_31_24.ts -> 11_31_24.ts.mp4
                        ├── 11_31_24.ts.mp4
                        ├── 12_01_24.ts -> 12_01_24.ts.mp4
                        └── 12_01_24.ts.mp4

