---
title: PMOS Network share
date: 2026-04-11
published: false
layout: post
---

## Network share

For those thinking of running an old phone as a server, in this post I'd like to confirm that you can connect to network (e.g. NAS  ) file shares.

Configuration is done in file /etc/fstab  ( file system table).

I won't detail how here since , given the start point, the configuration can be found by an internet search.

Just one word of warning, when the phone restarts, the network file shares will often try to mount before the phone's wifi network access is fully mounted....

 So it mounts what it knew before and the file system is not uptodate. This gets  confusing. 
 
 
