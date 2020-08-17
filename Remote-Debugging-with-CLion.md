# 1. Start Container

`docker-compose -f docker-compose.dev.yml up -d dev-server`

# 2. Configure CLion

Start CLion and open the project. Go to Clion -> Preferences -> Build, Execution, Deployment -> Toolchains. Add a new toolchain named Docker, set it to Remote Host, and configure the credentials pressing the Gear icon to the right of the field (Host: localhost, Port: 22, User name: root, Authentication Type: Password, Password: root). Then click Apply.

![Toolchain](images/remote-debugging-with-clion/001.png)

Go to Clion -> Preferences -> Build, Execution, Deployment -> CMake. Add a new profile and name it Debug-Remote. Set the toolchain to our previously created Docker toolchain. Then click Apply.

![CMake](images/remote-debugging-with-clion/002.png)

Go to Clion -> Preferences -> Build, Execution, Deployment -> Deployment. Select the existing Docker entry and fill out the information if ti isn’t already there. Ensure the Root path is set to /.

![Deployment](images/remote-debugging-with-clion/003.png)

Go to the Mappings tab and set your local project directory to be mapped to a directory in the container. Click Apply, then OK.

![Mappings](images/remote-debugging-with-clion/004.png)

# Notes

if you run into the error below, you can try the [workround](https://youtrack.jetbrains.com/issue/CPP-14168?_ga=2.95955039.270405141.1584977605-1487513931.1581428034).

```
Cannot read /path/to/TargetDirectories.txt
Cannot read CMake dependency information from /path/to/Makefile.cmake
```