Since PermissionsEx 2.x has a new commands structure different from both PermissionsEx 1.x and GroupManager, this page exists to provide equivalent commands for many common operations.
(This page is currently a stub, zml needs to finish it)

PermissionsEx 1.x               | GroupManager         | PermissionsEx 2.x (long)           | PermissionsEx 2.x (short)
------------------------------  | -------------------- | -------------------------------------- | --------------------------
/pex user zml group set mygroup | /manuadd zml mygroup | /pex user zml parent add group mygroup | /pex user zml par + mygroup
/pex user zml delete            | /manudel zml         | /pex user zml delete                   | /pex user zml del
/pex user zml group add agroup  | /manuaddsub zml agroup | /pex user zml parent add group agroup| /pex user zml par + agroup
/pex user zml group remove agroup | /manudelsub zml agroup | /pex user zml parent remove agroup | /pex user zml par - agroup
/promote zml                      | /manpromote zml        | /promote zml                       | /promote zml
/demote zml                       | /mandemote zml         | /demote zml                        | /demote zml
/pex user zml                     | /manwhois zml          | /pex user zml info                 | /pex user zml i 
