# Attribution

`rt1062-robot-controller/` builds on the Teensy 4.1 KiCad example project by Jens Chr Brynildsen, https://github.com/jenschr/Teensy-4.1-example, which follows PJRC's Teensy 4.1 reference schematic. The MIMXRT1062 core, the MKL02Z32 bootloader chip and the W25Q64 flash circuit come from that project. The motor drivers, servo outputs, IMU, microphone, power stage and board layout were added on top.

The original licence is reproduced below as it requires.

```
MIT License

Copyright (c) 2022 Jens Chr Brynildsen

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

The MKL02Z32VFG4 bootloader chip is sold preprogrammed by PJRC. A board built from this design needs one from https://www.pjrc.com/store/ic_mkl02_t4.html.
