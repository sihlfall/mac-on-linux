# BootX source availability

The source for the BootX loader built by Mac-on-Linux is available in this repository under [`bootx/`](./). The Apple-derived source is available under the Apple Public Source License. This tree includes [APSL 1.2](APPLE_LICENSE), and the individual source files carry their copyright and license notices. [Build instructions](../BUILDING) · [BootX build rules](Makefile)

Upstream added this source to the main MOL tree in November 2006, replacing the prebuilt loader. The project announced that the source integration also included a memory-map change. [SourceForge SVN r26](https://sourceforge.net/p/mac-on-linux/code/26/) · [Upstream announcement](https://sourceforge.net/p/mac-on-linux/news/)

MOL imported a prebuilt `mollib/drivers/bootx` in October 2006 that also shipped in 0.9.71_pre8 and 0.9.71. This repository's Git history omits that executable. The earlier developer documentation points to a separate BootX BitKeeper repository. Its archived index survives, and the source for that exact executable remains unverified. [SourceForge SVN r7](https://sourceforge.net/p/mac-on-linux/code/7/) · [Developer overview](../Doc/Dev/Overview) · [Archived BootX BitKeeper index](https://web.archive.org/web/20041009203519/http://mol.bkbits.net:8080/bootx-mol)
