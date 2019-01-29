**# Installing Xcode**

To compile anything on macOS (including YARP), you'll need to have Xcode installed. This can be done through the App Store.

Once installed, you need to install the Command Line Tools. To do this, open `Xcode`, go to `Xcode->Preferences->Downloads` and install `Command Line Tools`.

If you do not see the option install Command Line Tools, run the following on a terminal

```xcode-select --install```

Once this is done, you can now continue with the next installation steps.

**# Installing Homebrew**

Please install Homebrew using the following commands or visit and follow the official installation steps

```ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"```
After the installation, you can run the following command to check if your setup has been successful:

```brew doctor```

Updating and upgrading pre-existent Homebrew versions

If you had Homebrew already installed on your system, update and upgrade:

```
brew update
brew upgrade
```

Here we provide information for installing the YARP dependencies via Homebrew. In order to install the YARP dependencies enter the following command in a terminal:

* For compiling the required bindings (LUA, JAVA, PYTHON etc) you need swig

```brew install swig```

* For compiling the Qt5 GUIS:

```brew install qt5```

Now, add the environmental variable for Qt5

```
cd ~
open -a TextEdit .bash_profile
``` 
(if the file does not exists type `touch .bash_profile` beforehand.

and copy the following line

```export Qt5_DIR=/usr/local/opt/qt5/lib/cmake```

To refresh and load these environment settings type:

```source ~/.bash_profile```


Then follow the instructions as per Ubuntu 18 [here](https://github.com/icub-training/icub-training.github.io/wiki/Installation#download-the-code)