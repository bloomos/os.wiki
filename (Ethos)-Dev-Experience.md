# Dev Experience

Since OSTree is an immutable system, this presents a problem to developers and others who want to install custom software outside of [Snaps](https://github.com/bloomos/os/wiki/(Ethos)-Snaps). Solutions exist such as containers (Toolbox), layering over a system (Linuxbrew), etc...

Core tenants should be:
- Users have access to wide variety of packages.
- Packages should be up-to-date, potentially more-so than the underlying system.
- Supports usecases we didn't think of:
  * Example: how would a software dev install ROS (Robot Operating System, not a real OS) on their machine?
  * What about things like Tensorflow?
- Host vs. dev context should never be surprising.
- SDKs must work in Snap IDEs such as VSCode, CLion, etc...

## Prior Art

- **Fedora Toolbox:** https://github.com/containers/toolbox
  * This is a simple wrapper around `podman` (basically Docker) that runs a container with normal package manager.
- **Linuxbrew:** https://brew.sh/
  * Port of famous Homebrew package manager from macOS.

## Toolbox vs. Linuxbrew

### Linuxbrew

**Pros:**

- Wide variety of packages.
- Familiar for those coming from macOS.
- 'Just works' in IDEs.

**Cons:**

- ABI compatibility can be surprising, especially with `pkg-config`. Figuring out which context you're in can be very difficult.
- Packages are very macOS-centric, as one might expect. There are awesome people working on Linuxbrew specifically, but things like `swift` don't work.

### Toolbox w/ Ubuntu base

**Pros:**

- ABI compatibility is 1/1 and never surprising.
- SDKs would work in IDEs because we could just break into the container's file system (no need to worry about ABI).

**Cons:**

- Limited package availability for Ubuntu (sounds crazy).
  * PPAs are often rabbit holes and Debian packaging can be prohibitively complex.
- Since we're on an LTS release (even if we weren't), packages could get way behind what devs need.
- Unable to do things like `xdg-open` inside the container.

### Toolbox w/ Arch Linux base

**Pros:**

- Containerizing Arch Linux makes ABI incompatibility (see Cons) unsurprising.
- Lots of packages, all guaranteed to work on Linux.
  * __Big win here.__
  * A crazy amount of source packages are on the AUR if not official repos.

**Cons:**

- `pacman` CLI has steep learning curve:
  * Really nice once you get the hang of it
  * This is about 50 copy-pastes later
- Very small ABI compatibility.
- Unable to do things like `xdg-open` inside the container.
- IDEs may have trouble.

## Solution