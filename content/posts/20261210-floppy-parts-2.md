+++
title = "20261210 Floppy Parts 2"
date = "2026-12-10T08:18:42-06:00"
#dateFormat = "2006-01-02" # This value can be configured for per-post date formatting
author = ""
authorTwitter = "" #do not include @
cover = ""
tags = ["floppy disks"]
keywords = ["", ""]
description = ""
showFullContent = false
readingTime = false
hideComments = false
+++

Time to get floppy.

<!--more-->

### disk 1

![disk](/images/fp2/disk1cover.jpg)

These are all pretty uneventful looking disks, though that might be a `5` on the shutter? Or an `S`. But let's pop it in.

![disk](/images/fp2/disk1-1.png)

We are greeted with no file structure and three files with no extensions. Which means, you know it, we can't open them. 

(Not pictured but I did try to open `CORRCT95` with LibreOffice but it failed. Womp womp.)

### disk 2

![disk](/images/fp2/disk2cover.jpg)

This one is even more blanker on the front.

![disk](/images/fp2/disk2-1.png)

But inside we have a few more things - a folder structure! Extensions! What more could you ask for? Perhaps... a secret message?

![disk](/images/fp2/disk2-2.png)

![disk](/images/fp2/disk2-3.png)

I guess it's not really so secret, in that it's a boot disk for Red Hat Linux. The rest of the folders contained system files I couldn't do much with. I did try to load the `initrd.img` file but that attempted to copy the image to the same floppy disk it was reading off of, so I backed out of that process.


### disk 3

![disk](/images/fp2/disk3cover.jpg)

And for my third trick: it's red. 

![disk](/images/fp2/disk3-1.png)

Loading it up gives us a few things, the `AUTOEXEC.BAT` screams DOS installer. Poked in the LL3 folder for fun, and there was a `README.DD` which successfully opened:

![disk](/images/fp2/disk3-2.png)

So we have a program name. And now we know where the `3` comes from. Since I'll be damned if I go through the process of imaging this disk and loading that in my Windows 98 machine just for testing, a quick AltaVista search of the program name gives us this:

![disk](/images/fp2/disk3-3.png)

*LapLink* would also make a great name for a strip club.

Until next time, floppers.

---



If you want to get ahold of me, you can now reach me at floppyparts@proton.me. Send me whatever you want.

![floppies](/images/spinning-floppies.gif "floppies")

 <script data-goatcounter="https://floppyparts.goatcounter.com/count" async src="//gc.zgo.at/count.js"></script>