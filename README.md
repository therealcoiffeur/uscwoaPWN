# uscwoaPWN

![alt-text](Captures/logo.png)

Works on all versions of macOS, from OS X El Capitan (version `10.11`) to macOS
Golden Gate (version `27.0.1`).

Technical details are available at [https://therealcoiffeur.com/a2.html](https://therealcoiffeur.com/a2.html).

![alt-text](Captures/poc.png)

> `uscwoaPWN` is just one of the many exploits included in the tool `9bites.py`.

## [TIOCSTI hardening](https://isopenbsdsecu.re/mitigations/tiocsti/)

In 1985, John Bruner sent [an email](http://securitydigest.org/unix/archive/015)
to the *Security Digest* mailing list, about TIOCSTI-related security issues.
Four years later, Ken Stauffer and Theo de Raadt wrote [a famous exploit](https://seclists.org/bugtraq/1997/Oct/122)
for SunOS based on it.
In 1997, halflife wrote a [Phrack article](http://phrack.org/issues/50/5.html)
mentionning how TIOCSTI can be abused on Linux too. In 2012, halfdog wrote a
[comprehensive article](http://www.halfdog.net/Security/2012/TtyPushbackPrivilegeEscalation/)
on the topic.

Since June 2015, Android [has a tty ioctls allowlist](https://android.googlesource.com/platform/system/sepolicy/+/de9b5301a14abf388589b06e819bb001d69e0cf1%5E%21/#F1),
thanks to Jeffrey Vander Stoep.

In February 2016, spender added a `GRKERNSEC_HARDEN_TTY` option to grsecurity.

Since the 28th of [June 2017](https://marc.info/?l=openbsd-cvs&m=149870941319610), thanks
to Theo de Raadt, TIOCSTI is a no-op in OpenBSD.

In October 2022, Kees Cook [added](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=83efeeeb3d04)
a compilation time option as well as a sysctl to disabled TIOCSTI support in
the Linux kernel.

Unfortunately, there are still trivial bypasses in certain
conditions, like `dd86f6ffd0ef73998eaab40b74b83ea5` in tty.

In March 2023, Shawn Webb [made](https://git.hardenedbsd.org/hardenedbsd/HardenedBSD/-/commit/c7d6d4bb4874720d9dab1625df62c2ea6eeb9df5)
calls to the TIOCSTI ioctl fail with `EPERM` when the `hardening.harden_tty` sysctl is set,
on HardenedBSD.

In August 2023, `TIOCLINUX SETSEL/PASTESEL/SELLOADLUT` were [patched](https://lore.kernel.org/all/20230828164117.3608812-2-gnoack@google.com/)
by [Hanno Böck](https://hboeck.de/en/), and landed in Linux 6.7 in early 2024.
To exercise these IOCTL commands [in 2024](https://git.kernel.org/pub/scm/docs/man-pages/man-pages.git/commit/?id=846876d13a446836ca19ba1f619515a2cd992217)
`CAP_SYS_ADMIN` is needed.

This is a low-hanging hole that should be now closed in every UNIX.

## Reference

- [https://isopenbsdsecu.re/mitigations/tiocsti/](https://isopenbsdsecu.re/mitigations/tiocsti/)
- [Bug 293485 - TTY injection using TIOCSTI ](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=293485)
