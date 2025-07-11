Setting up a home server wasn't all smooth sailing. On one hand, I wish it were, on the other, I'm glad for all difficulties. It was genuinely a fun experience having to research issues and find those vague solutions! This page is dedicated to the various challenges, roadblocks, and unexpected issues I encountered along the way—and what I learned from them. If you're following in my footsteps, maybe you can avoid some of these pitfalls!

## Hardware Hiccups
I was initially skeptical about whether running a home server off my MacBook was even possible. There isn't much documentation for this process on Apple computers, but it turns out it's pretty similar to any other machine: hold down the right key to get to the boot menu and select the flash drive with your server OS.

At first, I tried to set up the server on Wi-Fi, but I ran into all sorts of funky issues—connection drops, weird inconsistencies, you name it. I don't remember every detail, but I learned pretty quickly that Wi-Fi is NOT the way to go for a home server. Eventually, I bit the bullet and got an ethernet cable and a switch. Problem solved.

I was extremely fortunate that nothing in my laptop was faulty (other than the cracked screen, which you don't need for a server). Still, it was a bit of a spectacle having to squint at a broken, strobing display during the initial OS installation. Not recommended for your eyes, but it worked!

## Installation Woes
I was a little confused about the OS install and, honestly, really paranoid that I’d gotten something wrong. The configuration screens were confusing to a beginner like me—even though, in reality, you mostly just need to hit 'Enter' a bunch of times. I distinctly remember messing with some settings, getting nervous, and just thinking, “screw it,” and reinstalling Ubuntu two times just to make sure any damage I’d done got reset.

Beyond that, drivers scared me. As a beginner, drivers are one of those things that feel like a black box—if something doesn’t work, is it a driver issue? How do you even check? I vaguely remember having to update them somehow, but the process was confusing and not well-documented. It’s hard to know which drivers you need, where to get them, or if the OS already has them. For anyone new, just know that if something isn’t working (like Wi-Fi, sound, or graphics), it’s probably a driver issue, and it’s okay to Google a lot or even start over if you need to.

## Networking Nightmares
Oh my god, figuring out networking as a noob was intimidating. I had to learn the difference between NetworkManager and networkd, realize I was actually running the other, and that my efforts to set a static IP for my server were in vain because I was editing the wrong config file and... yeah. Regardless, I ended up resorting to reserving the IP in the router's DHCP pool. It's easier and actually more reliable.

Thankfully, getting a dynamic DNS server (as opposed to getting a static IP for your router) was a painless process thanks to DuckDNS :D

## Security Snafus
I may or may not have locked myself out from SSH-ing into my home server several times because of some... questionable firewall rules. Every time it happened, I had to physically open up my laptop, log in locally, and disable or reset the firewall to regain access. It was a good (if slightly embarrassing) reminder to always double-check your firewall rules—especially when working remotely 😵‍💫

## Other Oddities
Funny moment (not so funny if I didn't catch it until a month later)—I set up an automatic daily backup using Git, committing and pushing changes in important files on the server. I swear my initial testing showed it working, but only after checking a few days later did I realize the script wasn't actually committing anything. After an hour of wrangling with file permissions, testing out different scripts, and banging my head against a wall, I finally got it. Lesson learned. Always double-check your automation so you don't have to find out the hard way it wasn't working.
