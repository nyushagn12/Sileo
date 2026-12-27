# Hvrizxn Packages (Sileo fork)

This is a lightly modified fork of [Sileo](https://github.com/Sileo/Sileo) for
Hvrizxn. Changes:

- Default bundle id `com.hvrizxn.packages` and display name `Hvrizxn Packages`.
- Adds the official Hvrizxn repository to the default source list.
- Serves as the package-manager frontend base for Hvrizxn's TweakCore backend.

Hvrizxn's own semi-jailbreak package manager is backed by TweakCore's
transactional `.deb` translator/simulator; Sileo's root/APT daemon assumptions
are not used in that path.
