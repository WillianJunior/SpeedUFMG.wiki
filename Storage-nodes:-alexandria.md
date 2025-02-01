# OS
 - el9.5
 - Rocky 9.5

# Configurations required:
 - LDAP auth from CRC
 - Storage mounting:
   - /dfs/scratch: Global user storage
   - /dfs/etc: Management etc config files for services of SONIC2
 - ZFS:
   - Scratch and etc devices formated with zfs
   - Raid config:
   - raid-z + X spares???