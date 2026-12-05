Debian uses the APT toolset to download software packages
Basically kali is a debian based distro so it uses apt to download
sudo apt install _name_
or you can do remove thats the package manager
also you can use wget with a link like github to directly download something

ssh is a secure shell used to connect to a server from a remote location like your pc and execute commands there
how to connect : ssh starts a secure shell then we need a username and an adress or host and then a port so the command looks like
ssh username@username.some.host -p port_number
port number is the port number the server is listening for people to connect
default is 22
so far ive used ls, cd, find the basics
to select a file with special characters or spaces put it in a string and add ./ or -- to make the terminal know everything after that is a file name like this cat ./"  -This file is readable"
you can also filter with find by size, type and if its executable for example a file that is 760 bytes and non executable
find -type f -size 760c ! - executable
