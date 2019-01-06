_*This is not a programming tutorial and assumes you have familiarity with at least one programming language. This also assumes you have a text editor or IDE of choice or know how to obtain one (I use Visual Studio Code)_

1. Follow the instructions* for setting up the esp-idf toolchain on you dev machine. Found here: https://docs.espressif.com/projects/esp-idf/en/stable/get-started/index.html#setup-toolchain

*1.1 (**READ THIS BEFORE DOING 1**). At the "Get ESP-IDF" step, you will not be cloning the provided repository. You will be using the modified one from crash override found here: https://github.com/OtherCrashOverride/esp-idf

2. Clone the source of this repository to the desired location. Navigate a terminal to the homebrew-example subfolder and run 'make' to ensure it builds correctly

3. Install the GNU Image Manipulation Program (GIMP)

4. You're ready to move on to the next page where we discuss preparing graphics for use in our game

5. (Optional) Prior to this project, I watched and followed along this video demonstrating how to build a tetromino game in console. You may find it useful for grasping the general game logic as well as learning to  think in terms of xy offsets of a 1 dimensional data structure. https://www.youtube.com/watch?v=8OK8_tHeCIA