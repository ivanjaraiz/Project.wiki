Para crear una aplicación gráfica de usuario que pueda correr en la Ultra96 necesitamos los siguiente recursos. 
En primer lugar, a nivel hardware, la tarjeta Ultra96. En segundo lugar, a nivel software necesitamos Petalinux 2018.3, el BSP de la tarjeta y en entorno Qt Creator. El sistema operativo que usaremos en el PC es Ubuntu o máquna virtual con Ubuntu.  Una vez se tienen los recursos se procede a realizar los siguientes pasos: 

* Se genera el proyecto Petalinux. 

 ** petalinux-create -t project -n ultra96_qt -s {path to downloaded BSP file}**

* Entrar en el directorio principal del proyecto Petalinux. 

 **cd ultra96_qt**

* Suministramos el .hdf para la herramienta Petalinux. 

**petalinux-config --get-hw-description=./hardware/ULTRA96V1_2018_3/ultra96v1_petalinux.sdk/**

* En en la interfaz de gráfica de petalinux la habilitación de QT. 

** petalinux-configure -c rootfs**

* Posteriormente, se compila el proyecto y generamos el BOOT.bin. 
Nota: El BOOT.bin encapsula el fsbl, u-boot, pmufw, bit. 

* copiamos los ficheros BOOT.bin y Image.ub en la SD. 