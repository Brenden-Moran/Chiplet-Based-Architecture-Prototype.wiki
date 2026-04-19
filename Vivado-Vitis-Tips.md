# Vivado

* Always check clock frequency VS expected clock frequency for a block

# Vitis

## General Tips
* When updating your XSA file you need to make a new platform for it every time, otherwise your applications will not compile
* If your memory map has changed you need to create new applications, without a new application your CPU will trap
* We recommend making a HelloWorld application as it will create basic initializers for you, this is part of the reason for updated memory map issues

## Starting A Multi core CPU
Go to the launcher.json for one of your CPU cores. Add another processor to the table and set it to your second CPU, next point the application to the second ELF file and copy over all the check boxes from the first CPU. Now you should be able to launch.