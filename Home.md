Welcome to the cloudpebble-composed wiki!

Also see https://github.com/iSevenDays/cloudpebble-composed

handle greater load for qemu) and how I fixed this issue was to add this line above the ./configure under the qemu-controller Dockerfile: `cd util && \ sed '43,51 s/.*//g' memfd.c > memfd.c.1 && mv memfd.c.1 memfd.c && \ cd .. && \` 

From https://www.reddit.com/r/pebble/comments/bza6yq/how_to_get_cloudpebble_working_on_a_local_computer/

How to get CloudPebble working on a local computer
Dev

So a bunch of you guys asked me how I got CloudPebble working in order for me to develop my watchapp last post so I thought I would write it up here.


EDIT: I have a working copy of CloudPebble currently hosted. You can register @ http://dev.vsys.ml/accounts/register/ and login @ http://dev.vsys.ml/accounts/login/ (Please do not break it, or I will have to take it down). Also note that CloudPebble Developer Connection does not work


EDIT 2: If you want to change the IP address of the instance, run grep -rnw . -e '192\.168\.99\.100' between steps 3 and 4 and replace each instance of 192.168.99.100 listed with your IP address. This tutorial will assume that the IP address is 192.168.99.100 but replace that address with your newly set one


Preface: Before attempting this, try using the Rebble CLI tool (in most cases it will probably be better for what you need). However if you are still wanting the CloudPebble experience, read on.


THIS CONFIGURATION REQUIRES THAT WHATEVER COMPUTER YOU USE FOR DEVELOPMENT ON CLOUDPEBBLE TO BE ABLE TO CONNECT TO YOUR CLOUDPEBBLE INSTANCE AT: 192.168.99.100 (I will explain my workaround for using it on another computer besides localhost)


Step 0a: Make sure you have your computer IP address (or VPN address, as long as your computer can access itself at the address) at 192.168.99.100 (or your IP address, if following instructions above).

Step 0b: Make sure you have a copy of Docker and Git installed, and that port 80 is free

Step 1: Clone this repository into a directory using git: https://github.com/ElijahZAwesome/cloudpebble-composed

git clone https://github.com/ElijahZAwesome/cloudpebble-composed

Step 2: Open the downloaded folder and cd into the cloudpebble-ycmd-proxy folder:

cd cloudpebble-composed/cloudpebble-ycmd-proxy

Step 3: Edit Dockerfile and add RUN mkdir ~/.gnupg && echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf above line 21 (below the line with # gpg keys listed at https://github.com/nodejs/node)

nano Dockerfile

Step 4: Go back to the root folder and run ./dev_setup.sh

cd ..
./dev_setup.sh

Step 5: Start up CloudPebble using Docker

docker-compose up

Step 6: Access CloudPebble at either localhost or 192.168.99.100 (or your IP address, if following instructions in EDIT 2) and check that it works

http://192.168.99.100/

Step 7: Make a local account via /accounts/register/

http://192.168.99.100/accounts/register/

Step 8: Login to your CloudPebble instance with /accounts/login/ (You will need to do this every time you want to login)

http://192.168.99.100/accounts/login/

Step 9: Have fun developing your Pebble Watchapps/Watchfaces and be sure to share them


If you are wanting to use this outside of just your localhost, I suggest using a VPN and get the computers to use the CloudPebble instance to be able to connect to the CloudPebble instance using the IP address: 192.168.99.100


If you require any help setting this up, feel free to comment or PM me

If you have any suggestions to make this guide better, also feel free to comment or PM me