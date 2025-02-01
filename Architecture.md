# Overview

SONIC2 is composed of two main services: Slurm and NFS.

## Nodes
 - Login: ostia nodes
 - Management: roma nodes
 - NFS: alexandria nodes
 - Compute: gorgona nodes

## Network
 - No DHCP/DNS used
 - Only static IPs and /etc/hosts file for naming
 - All nodes directly accessible from login.dcc.ufmg.br
 - No direct internet access

## Security
 - All communication tunneled through SSH
 - No other protocols except munge and NFS
 - Using CRC LDAP

## Slurm
 - HEAD on roma
 - Mail service from CRC
 - Slurmdb on roma
 - Login nodes away from HEAD node without load balance

## Storage
 - Centralized on each alexandria node
 - Using project quotas (no individual user quota)
 - Using local caching on compute nodes (does it work?)
 - Storage spaces:
   - /dfs/scratch: global user storage
   - /dfs/etc: global cluster config files
