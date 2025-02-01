# OS
 - el9.5
 - Rocky 9.5

# Configurations required:
 - LDAP auth from CRC
 - Slurm client
 - Storage:
   - Mount NFSs
   - Mount /tmp and /home in different devs (avoid single user breaking the node by using all local storage)