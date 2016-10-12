# Initial Setup

If you don't have packer on your machine, install it: https://www.packer.io/downloads.html

git clone https://github.com/joshuaswarren/magemalt.git

# Building the base box

cd magemalt
make

# Editing the base box

The base box is built based on all of the scripts in magemalt/scripts. To add new packages, edit the appropriate script such as dev-packages.sh, magento1.sh, magento2.sh, etc.

# Common Errors

"xcrun: error: invalid active developer path " means you need to run: code-select --install

"Build 'vmware' errored: Failed creating VMware driver: Unable to initialize any driver for this platform. " - this means you don't have vmware installed. As we currently only build for Vagrant, that's OK, you can ignore this error.

