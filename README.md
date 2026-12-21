# Home-Assistant-Matter-Bridge

!["Home-Assistant-Matter-Bridge"](./docs/assets/hamb-logo-small.png)

---

> [!WARNING]
> **This project is no longer maintained and has been archived.**
>
> Its successor is [**go-ha2fabric**](https://github.com/thingfabric/go-ha2fabric):
> the same idea — your Home Assistant entities as one bridge for Apple Home,
> Google Home and Amazon Alexa — written anew in Go on
> [go-fabric](https://github.com/thingfabric/go-fabric), a Go implementation
> of Matter that follows matter.js as its reference implementation. One
> binary, no Node.js runtime, a Home Assistant add-on with a web UI, and the
> entity-to-device-type mapping as its own tested table
> ([go-hamapping](https://github.com/thingfabric/go-hamapping)).
> Please use it instead.

---

## About

This project simulates bridges to publish your entities from Home Assistant to any Matter-compatible controller like
Alexa, Apple Home or Google Home. Using Matter, those can be connected easily using local communication without the need
of port forwarding etc.

---

## Acknowledgments

This project is a fork of the original [Home Assistant Matter Hub](https://github.com/t0bst4r/home-assistant-matter-hub)
created by [t0bst4r](https://github.com/t0bst4r). A huge thank you to t0bst4r for the fantastic work and foundation
that made this project possible!

---

## Documentation

Please see the [documentation](./docs/README.md) for installation instructions,
known issues, limitations and guides.

---

## Migrating to go-ha2fabric

The add-on will not receive any further updates. To switch:

1. **Settings** → **Add-ons** → **Add-on Store** → **⋮** (menu top right) →
   **Repositories** → add `https://github.com/SukramJ/go-ha2fabric`.
2. Install **go-ha2fabric**, set its `passcode`, start it and pair the QR
   code from its **Web UI** in Apple Home, Google Home or Alexa
   (see its [README](https://github.com/SukramJ/go-ha2fabric#quickstart)
   and [add-on documentation](https://github.com/SukramJ/go-ha2fabric/blob/main/addon/DOCS.md)).
3. **Settings** → **Add-ons** → uninstall **Home-Assistant-Matter-Bridge**
4. **Settings** → **Add-ons** → **Add-on Store** → **⋮** →
   **Repositories** → remove this repository

A bridge is a new Matter node: the controllers see go-ha2fabric as a new
accessory, so remove the old bridge from them after pairing the new one.

---
