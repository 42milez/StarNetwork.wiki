# 1. Start Container

`docker-compose up -d dev_server`

# 2.Configure CLion

Start CLion and open the project. Go to Clion -> Preferences -> Build, Execution, Deployment -> Toolchains. Add a new toolchain named Docker, set it to Remote Host, and configure the credentials pressing the Gear icon to the right of the field (Host: localhost, Port: 22, User name: root, Authentication Type: Password, Password: root). Then click Apply.

![Toolchain](https://raw.github.com/wiki/42milez/p2p-techdemo/images/Remote-Debugging-with-Clion/001.png)

Go to Clion -> Preferences -> Build, Execution, Deployment -> CMake. Add a new profile and name it Debug-Remote. Set the toolchain to our previously created Docker toolchain. Then click Apply.

![CMake](https://raw.github.com/wiki/42milez/p2p-techdemo/images/Remote-Debugging-with-Clion/002.png)

Go to Clion -> Preferences -> Build, Execution, Deployment -> Deployment. Select the existing Docker entry and fill out the information if ti isn’t already there. Ensure the Root path is set to /.

![Deployment](https://raw.github.com/wiki/42milez/p2p-techdemo/images/Remote-Debugging-with-Clion/003.png)

Go to the Mappings tab and set your local project directory to be mapped to a directory in the container. Click Apply, then OK.

![Mappings](https://raw.github.com/wiki/42milez/p2p-techdemo/images/Remote-Debugging-with-Clion/004.png)
