# Dev Experience

Since OSTree is an immutable system, this presents a problem to developers and others who want to install custom software outside of [Snaps](https://github.com/bloomos/os/wiki/(Ethos)-Snaps). Solutions exist such as containers (Toolbox), layering over a system (Linuxbrew), etc...

Core tenants should be:
c

## Prior Art

- https://github.com/containers/toolbox
- https://brew.sh/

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

- 

## Solution