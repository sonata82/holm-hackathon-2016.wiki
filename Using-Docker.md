https://hub.docker.com/r/agileek/ionic-framework/

# Find connected Android devices
    docker run -ti --rm -p 8100:8100 -p 35729:35729 --privileged -v /dev/bus/usb:/dev/bus/usb -v $PWD:/myApp:rw agileek/ionic-framework adb devices

# Install bower dependency
    docker run -ti --rm -p 8100:8100 -p 35729:35729 -v $PWD:/myApp agileek/ionic-framework bower install ngCordova --save-dev --allow-root

# Add Ionic plugin
    docker run -ti --rm -p 8100:8100 -p 35729:35729 -v $PWD:/myApp agileek/ionic-framework ionic plugin add https://github.com/apache/cordova-plugin-whitelist.git

# Add Cordova plugin
    docker run -ti --rm -p 8100:8100 -p 35729:35729 -v $PWD:/myApp agileek/ionic-framework cordova plugin add com.unarin.cordova.beacon
