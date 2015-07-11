Let's say you want to change ip address during build so that your board boots up with this ip address.

Changing ip value in **build_dir/target../etc/config/network** won't work because when you **make**, all the values will be reset

**SOLUTION**:

Create a directory called **files** in build root. copy build_dir/target../etc/config/network with same path hierarchy in **files** folder and edit the file

```
cp build_dir/target.../etc/config/network files/etc/config

#edit now

make

#check 'network' file in build_dir now
```