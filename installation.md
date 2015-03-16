# Getting and installing Aspen
Right now, the only way to install aspen is from source from Github. Eventually our goal is to provide a downloadable archive of the source along with patches to upgrade from individual versions.

## dependencies
Aspen only depends on a few different libraries. You may either download them from the package repository of your favorite distribution, or compile them from source if needed.
* openssl
* zlib

In order to download these on debian: 
```apt-get install libssl-dev zlib1g-dev```

## compiling and running
Checkout the repository:  
```git clone https://github.com/sorressean/aspen.git```  
Change to the source directory:  
```cd aspen/src```  
Compile Aspen:  
```make -j$(($(nproc) +1))```  
Run Aspen:  
```cd ..;./startup```  
