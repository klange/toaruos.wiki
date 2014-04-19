# FAQs
## Meta
### 1. Why is the primary development branch called `strawberry-dev`?

This dates to 2012 when there were three development branches in which I was working on multiple different features. I named the branches after three flavors of Neapolitan ice cream: Strawberry, chocolate, vanilla. Vanilla contained a mostly "bare" branch from a last-known stable point. Most of the things in Chocolate were either abandoned (included an attempt to fix up kernel headers) or ended up in Strawberry out of necessity. Eventually, Strawberry was the only branch I worked on, and `master` became an occasional dumping ground for "stable" code.

### 2. What does the name mean / where does it come from?

とある is a piece of Japanese grammar that means something along the lines of "a certain..." or "some such...". When とあるOS first started, I was (still am) a fan of とある科学の超電磁砲 (A Certain Scientific Railgun). It's commonly misstated that とあるOS is named after とある魔術の禁書目録 (A Certain Magical Index), but I'm actually not really a fan of Index. The name also fits with a common naming pattern in hobby OSes of being generic; it roughly translates to a "A Certain OS".

## Technical

### 1. Is とあるOS a Linux distribution?

No, not at all. とあるOS's kernel is entirely in-house (though it was initially based on a few "getting started" guides for x86 kernels). The userspace is built against newlib, a C library typically used for embedded systems but also well known in the hobby OS community for being relatively easy to port (if lacking in some features for the sake of simplicity). The GUI and apps are mostly in-house, barring some ports.

### 2. How does とある's GUI work?

The GUI uses a compositing window server that operates on shared memory regions. Clients use a とある-specific socket interface to connect to the server and then negotiate the allocation of window textures and communicate events like mouse and keyboard input. The compositor and its API are known as **Yutani**, an homage to both Wayland and the *Alien* franchise (from the name of the fictional megacorp Weyland-Yutani).