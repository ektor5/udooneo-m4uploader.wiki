Welcome to the udooneo-m4uploader wiki!

### Export
    autoconf
    automake
    make distcheck DESTDIR=src

### Debianize
    for i in *.tar.gz 
    do  
        f=`sed 's/\(.*\)-\(.*\)\.tar\.gz/\1_\2.orig.tar.gz/' <<< $i` 
        mv $i $f 
    done
    

