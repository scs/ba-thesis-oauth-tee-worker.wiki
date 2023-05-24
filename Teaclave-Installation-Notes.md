## OS
* I chose to dual boot Ubuntu 20.04 LTS (Desktop because Server was too tedious - also, following this [issue](https://github.com/intel/linux-sgx/issues/849) which states that it "should" work) to facilitate the usage of teaclave
* This suggestion came from Thomas but also from a variety of sources online

## Activating Intel SGX
* I had to use the Intel SGX Activation App found [here](https://www.intel.com/content/www/us/en/support/articles/000058952/software/intel-security-products.html)
* My Windows BSODed after activation because my **BIOS' SGX setting was in "Software Controlled" I had to switch it to "Enabled"**
* Activation was successful after enabling the setting
* On the Ubuntu install `ls /dev/isgx` worked after installing the sgx driver (the correct version was found [here](https://download.01.org/intel-sgx/latest/))

## `libprotobuf10`
* I got a lot of errors when trying to install teaclave dependencies concerning a "virtual package" `libprotobuf10`
* To solve this : **I had to install `libprotobuf10` manually from [here](https://packages.ubuntu.com/bionic/amd64/libprotobuf10/download)**

