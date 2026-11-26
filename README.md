# Pāura packages

The signed package repository of [Pāura](https://yves0112.github.io/paura-packages/), a desktop
built on Fedora. Pāura's system image already holds these packages and updates itself; this
repository is for Fedora installs that add Pāura with dnf, and for packages layered on the image.

There is no source here: the packages are built and signed elsewhere and published to this
repository's page (the metadata) and its release (the packages). The source of the free software
packaged here (Whiri, GPU Screen Recorder, scx, Kwi's terminal module) is published beside it, as
their licences ask.

## Add it

    sudo curl -fsSLo /etc/yum.repos.d/paura.repo https://yves0112.github.io/paura-packages/paura.repo

dnf asks you to trust Pāura's package key the first time. Check that it shows this fingerprint:

    19A8 4984 ACC5 5B64 86BF 60C3 79E6 612A E917 40E7

Every package, and the repository's metadata, is signed with it.
