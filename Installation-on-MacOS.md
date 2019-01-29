## Installing Xcode
To compile anything on macOS (including YARP), you'll need to have Xcode installed. This can be done through the App Store.

Once installed, you need to install the Command Line Tools. To do this, open `Xcode`, go to `Xcode->Preferences->Downloads` and install `Command Line Tools`.

If you do not see the option install Command Line Tools, run the following on a terminal:
```sh
$ xcode-select --install
```
Once this is done, you can now continue with the next installation steps.

## Installing Homebrew
Please install Homebrew using the following commands or visit and follow the official installation steps.
```sh
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
After the installation, you can run the following command to check if your setup has been successful:
```sh
$ brew doctor
```

## Updating and upgrading pre-existent Homebrew versions

If you had Homebrew already installed on your system, update and upgrade:
```sh
$ brew update
$ brew upgrade
```

## Installing the YARP dependencies via Homebrew.
In order to install the YARP dependencies enter the following commands via terminal:

- For compiling the required bindings (LUA, JAVA, PYTHON etc) you need swig:
    ```sh
    $ brew install swig
    ```
- For compiling the Qt5 GUIS:
    ```sh
    $ brew install qt5
    ```

Now, add the environmental variable for Qt5:
```sh
$ cd ~
$ open -a TextEdit .bash_profile
``` 
(if the file does not exist, type `touch .bash_profile` beforehand) and copy the following lines:
```sh
export Qt5_DIR=/usr/local/opt/qt5/lib/cmake
```

To refresh and load these environment settings type:
```sh
$ source ~/.bash_profile
```

Then, follow the [instructions as per Ubuntu 18](Installation#download-the-code).