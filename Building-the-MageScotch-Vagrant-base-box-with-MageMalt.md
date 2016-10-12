# Initial Setup

If you don't have packer on your machine, install it: https://www.packer.io/downloads.html

git clone https://github.com/joshuaswarren/magemalt.git

# Building the base box

cd magemalt
make

# Editing the base box

The base box is built based on all of the scripts in magemalt/scripts. To add new packages, edit the appropriate script such as dev-packages.sh, magento1.sh, magento2.sh, etc.

# Testing the base box

After making your changes, run make again. 
After the build finishes, cd to the test subdirectory
Edit the Vagrantfile in the test subdirectory so that this line: "config.vm.box_url = "file://../ubuntu-1404-dev-vbox-new-2.box"" - points to the output of your last build. You can confirm the file name by running ls -l *.box in the magemalt directory after your build.
Run vagrant up, and use this test environment like you would normally use MageScotch. 

# Uploading the base box for distribution

Currently only the project admin has access to upload the base box for distribution. Once you've confirmed your changes don't break any existing functionality, submit a pull request to the MageMalt project, and I will review it, merge it, build a new base box and upload it. 

# Common Errors

"xcrun: error: invalid active developer path " means you need to run: code-select --install

"Build 'vmware' errored: Failed creating VMware driver: Unable to initialize any driver for this platform. " - this means you don't have vmware installed. As we currently only build for Vagrant, that's OK, you can ignore this error.
