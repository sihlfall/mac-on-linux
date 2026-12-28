# Mac-on-Linux

Mac-on-Linux (MOL) runs classic Mac OS and Mac OS X guests on PowerPC Linux hosts. This repository preserves the available source history and release snapshots as a starting point for continued development. Samuel Rydh started MOL, and Joseph Jezak and other contributors continued it. [Original project](https://sourceforge.net/projects/mac-on-linux/) · [Contributor credits](CREDITS)

## Source layout

`main` brings the SVN source trees into one checkout. The emulator and Linux host modules are in [`src/`](src/), and BootX is in [`bootx/`](bootx/). [Emulator build instructions](BUILDING)

| Directory | Contents | History branch |
| --- | --- | --- |
| [`mac-drivers/`](mac-drivers/) | Classic Mac OS guest drivers | `mac-drivers` |
| [`osx-drivers/`](osx-drivers/) | Mac OS X guest drivers and installer | `osx-drivers` |
| [`mol-gui/`](mol-gui/) | Graphical frontend | `mol-gui` |
| [`mol-kernel-merge/`](mol-kernel-merge/) | Linux kernel integration work | `mol-kernel-merge` |

Each module's history branch retains its original paths and is a parent of the integration commit. [Classic Mac OS driver notes](mac-drivers/README) · [Mac OS X driver build instructions](osx-drivers/BUILDING)

## Preserved history

| Git ref | Source and coverage |
| --- | --- |
| `archive/sourceforge-svn` | All 171 revisions of the upstream SVN repository in its original directory layout, including `branches/`, `tags/`, and `trunk/`. The Git commits retain SVN author IDs, timestamps, messages, and revision references. The upstream baseline on `main` is trunk r171. [SourceForge SVN](https://sourceforge.net/p/mac-on-linux/code/HEAD/tree/) · [Git mirror used for cross-checking](https://github.com/ivanagui2/mac-on-linux-code) |
| `archive/debian-packaging` | All 171 revisions of the independent Debian packaging repository, including 123 that predate the October 2006 upstream SVN import. [Debian Alioth archive](https://alioth-archive.debian.org/svn/pkg-mol.tar.xz) |
| `archive/bitkeeper-of-stable` | Samuel Rydh's 13 Open Firmware changesets from 2002–2004 and the repository initialization record. This history survived in Debian's `mol-drivers-linux_0.9.70+1.orig.tar.gz`. [Debian package record](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=323473) |

The CVS vendor import survives as `INITIAL_IMPORT_VENDOR_TAG`. The original SVN tags are `INITIAL_IMPORT_RELEASE_TAG`, `mol-0.9.72_pre2`, and `mol-0.9.72`. The main pre-SVN MOL BitKeeper history remains unrecovered. [Archived BitKeeper index](https://web.archive.org/web/20041009202451/http://mol.bkbits.net:8080/MOL)

## Release snapshots

Tags under `snapshot/` identify independent snapshots of recovered source tarballs. Each snapshot commit records the original archive name and SHA-256 digest. The Git history omits the prebuilt BootX executable from the SVN import and the `0.9.71_pre8` and `0.9.71` snapshots.

| Snapshot versions | Source |
| --- | --- |
| `0.9.61`, `0.9.70` | Original source tarballs preserved by Debian. [0.9.61](https://archive.debian.org/debian/pool/contrib/m/mol/mol_0.9.61.orig.tar.gz) · [0.9.70](https://archive.debian.org/debian/pool/main/m/mol/mol_0.9.70.orig.tar.gz) |
| `0.9.71_pre8`, `0.9.71` | Joseph Jezak's Gentoo downloads preserved by the Wayback Machine. [0.9.71_pre8](https://web.archive.org/web/20060526055907id_/http://dev.gentoo.org:80/~josejx/mol-0.9.71_pre8.tar.bz2) · [0.9.71](https://web.archive.org/web/20070105142109id_/http://dev.gentoo.org:80/~josejx/mol-0.9.71.tar.bz2) |
| `0.9.71_pre9-dfsg` | Debian's repack of the prerelease. [Debian Snapshot](https://snapshot.debian.org/file/8947d02c42ad31e642d714b26da4cdda3286492e) |
| `0.9.72_pre2`, `0.9.72`, `0.9.72.1` | Published release tarballs. [SourceForge releases](https://sourceforge.net/projects/mac-on-linux/files/) |

## Community archives

The original mailing lists and trackers are available on SourceForge. The Wayback Machine also preserves parts of the earlier mailing-list archive. [Bugs](https://sourceforge.net/p/mac-on-linux/bugs/) · [Feature requests](https://sourceforge.net/p/mac-on-linux/feature-requests/) · [Mailing lists](https://sourceforge.net/p/mac-on-linux/mailman/) · [Earlier mailing-list index](https://web.archive.org/web/20030604062619/http://maconlinux.org/lists/index.html)

## Licensing

See [COPYING](COPYING) for the GNU General Public License version 2, the [BootX source notice](bootx/SOURCE-NOTICE.md) for source availability, and the individual source files for copyright and license terms.
