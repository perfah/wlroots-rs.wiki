**Background**

“wlroots” is a library offering “[p]luggable, composable, unopinionated modules for building a Wayland compositor”, and “wlroots-rs” is an “attempt at rust binding” for this library, allowing people to use it in Rust. wlroots-rs depends on a “middle man”-library called wlroots-sys which automatically generates code that interfaces with the underlying C API. During 2019, wlroot-rs was unfortunately abandoned by the author who wrote a piece about this [here](http://way-cooler.org/blog/2019/04/29/rewriting-way-cooler-in-c.html). That is however not to say that need/interest for the project has vanished (currently, we are only two out of 120 people staring it on Github).

**Where did we come in?**

The abandonment of wlroots-rs effectively meant the same thing for wlroots-sys. That is unless someone actually decides to update wlroots-sys for standalone use. This is exactly what we have done. Our repository contains various updates, tweaks as well as some new features for standalone use. Due to the primary goal being just that - adjustment for standalone use - merging the progress back into wlroots-rs has been but a primary concern (as described in our proposal). That is not to say that the fork won’t allow for that in the future. Despite not being a primary concern, we did add a small merge request very late during the development. 

**What have we done?**

Here is a list of some of our changes:

- Exposed (updated to reflect) all wlr/protocols currently available [here](https://github.com/swaywm/wlroots/tree/master/protocol)
- Exposed (updated to reflect) all wlr/types currently available [here](https://github.com/swaywm/wlroots/tree/master/types)
- Updated all dependencies of wlroots-sys to the current versions (including the library suite “wayland-rs” to >=0.25.*)
- Fixed a bug where wlroots-sys would not compile. The multi-crate issue is described [here](https://users.rust-lang.org/t/unable-to-compile-syntex-syntax-using-rust-1-41/37710).
- Fixed a bug where the wlroots-sys crate would recompile every time you compile another crate that depends on wlroots-sys
- Added informative dependency checks as well as more constructive error messages for pkg-config when building default, static and unstable, for a smoother build process.
- Fixed errors with static build with new version of wlroots.
- Documentation: We found faulty c_interfaces references in the official wayland-scanner documentation. We reported this and it has been updated [here](https://smithay.github.io/wayland-rs/wayland_scanner/).
- Made wlroots-rs compile with our changes as well as new as with new versions of wlroots (in PR)

Note that the development has been merged into the "master" branch and not the "wlroots-sys" branch.