4.3.x

Install required packages
```
sudo apt-get install python-dev libfam-dev libpam0g-dev
```

Configure
```
./configure --without-ads --without-ldap --disable-cups --disable-iprint --without-acl-support --without-dmapi --without-libarchive --without-cluster-support --without-regedit --without-fake-kaserver --disable-glusterfs --disable-fault-handling --without-systemd --without-lttng --without-ad-dc --nopyc --nopyo 
```

This option will trigger compilation error, don't use it now.
```
--builtin-libraries=ALL
```

Build
```
make
```

Staging Install
```
make DESTDIR=/some-dir/ install
```


