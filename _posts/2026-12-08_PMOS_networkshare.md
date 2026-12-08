---
title: PMOS Network share
date: 2026-04-11
published: false
layout: post
---

## Network shares

For those thinking of running an old phone as a server, in this post I'd like to confirm that you can connect to network (e.g. NAS  ) file shares.

Configuration is done in file /etc/fstab  ( file system table).

I won't detail how to do that here since , given the start point, the configuration can be found by an internet search.

Just one word of warning, when the phone restarts, the network file shares will often try to mount before the phone's wifi network access is fully mounted....

 So it mounts what it knew before and the file system is not uptodate. This gets  confusing. 
 
 'Claude' advised me to put a local.d script to check the mounts are available.
 
 To give an idea, below is the file, but you'll need to adjust for whatwver you have....
 
 ````
 #!/bin/sh
need=0
mountpoint -q /mnt/nas || need=1
mountpoint -q /mnt/freebox || need=1
[ "$need" = 1 ] || exit 0

for i in $(seq 1 90); do
  ping -c1 -W1 192.168.1.80 >/dev/null 2>&1 &&
  ping -c1 -W1 192.168.1.254 >/dev/null 2>&1 && break
  sleep 2
done

mount -a

for c in $(docker ps -q); do
  docker inspect -f '{{range .Mounts}}{{.Source}} {{end}}' "$c" |
    grep -qE '/mnt/(nas|freebox)' && docker restart "$c"
done
 
 
 
 ```
