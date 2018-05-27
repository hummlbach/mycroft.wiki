### Building
Due to our lack of knowledge and time we've built it on a phone with root partition mounted rw:

- git clone --depth=1 https://github.com/hummlbach/mycroft mycroft-core
- cd mycroft-core
- sudo mount -o remount,rw /
- ./dev_setup.sh

### Running

Copy the mycroft-core directory from your build device and the arm-linux-gnueabihf directory built [here](https://github.com/hummlbach/mycroft/wiki/Bringing-to-life-and-test-some-mycroft-components) to the home folder of the device you want to run it.

- sudo apt-get install flac libportaudio2 git build-essential
- export PATH="$PATH/arm-linux-gnueabihf/bin"

