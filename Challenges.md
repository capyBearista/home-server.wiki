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

## The Great Migration
Moving from the apartment to a new family home meant moving the entire homelab — server, NAS, networking gear, everything. Though, I was *way* more worried about this than I needed to be.

It happened gradually, really. While everything was chugging along smoothly at the apartment, I finally put the ZimaBoard I got from my internship to use. It came preloaded with CasaOS, which was handy for getting started quickly. But as I dug deeper into Home Assistant configuration, I realized the containerized version just wasn't going to cut it. That's when I made the switch to Home Assistant OS fully, which gave me access to all the add-ons I needed — AdGuard Home, Tailscale, Z-Wave JS, and more.

As the move got closer, I was increasingly worried about how `horizon` would fare. Would setup be difficult? What if things just... break? I decided to stop overthinking it and just move everything at once — `horizon`, `ZeroDawn`, and all the supporting gear.

**What changed:**
- **Subnet:** Went from `192.168.0.0/24` to `10.0.8.0/22` — a completely different IP scheme
- **Router:** Swapped from a single TP-Link Archer AX11000 to a 3-node TP-Link Deco mesh
- **DuckDNS:** Had to point the dynamic DNS record to the new public IP
- **Port forwarding:** Had to redo all the rules on the new router
- **Server IP:** Updated from `192.168.0.100` to `10.0.8.20`

**What went smoothly:**
Surprisingly, *most of it*. The IP config changes really weren't painful at all — only a few services depended on hardcoded IPs, so those were quick fixes. DuckDNS was a one-liner update. Docker services came back up without drama once the network was settled.

**What didn't:**
I wasn't able to access some `horizon` services initially because of some CrowdSec configurations that were still referencing the old network. Took a bit of head-scratching to figure out, but once I tracked it down it was an easy fix.

**Lessons learned:**
- **Label your cables.** For the love of god, label your cables. I almost mixed up and lost a few because I told myself "yeah, I'll definitely remember what this does and is for..." Complete lies.
- It goes to show how dead-easy it can be to set up your own homelab — I'm sure it would've been way more difficult if I had some highly advanced setup, but for a bunch of Docker containers and a NAS, the move was smooth.
- Stop worrying and just do it. The anticipation was worse than the reality.
