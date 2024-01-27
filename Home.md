# Intro
This is WIP/Dev/whatever you like to name it
- things may break
- always have a backup
- not recommended for production
- testing was performed on empty default Gentoo installation (upgrades of existing installations might be troublesome, depending on existing setup)
- ...

# Concept
- Ebuild will take care of dependencies required to use [Froxlor](https://github.com/Froxlor/Froxlor)
- USE flags of this ebuild can be used to install dependencies for optional features
  - Configuration inside Froxlor will still be necessary in most cases
- Ebuild/emerge won't overwrite any possible shared config files (e.g. existing apache configuration), but instead make use of `CONFIG_PROTECT` / [dispatch-conf](https://wiki.gentoo.org/wiki/Dispatch-conf)
  - However Froxlor service configuration or cron jobs may overwrite config files without honoring `CONFIG_PROTECT`
- There will be no "How to use Gentoo" guide. You should know Gentoo basics or start reading official Gentoo documentation (https://www.gentoo.org/get-started/, https://wiki.gentoo.org, ...) before using this ebuild.

# Limitations
- Only tested with profile `default/linux/amd64/17.1` (-> e.g. no systemd support yet/untested/no config)
- Webinstaller will still use defaults in input fields not respecting USE flags (choose values corresponding to previously selected USE flags)
- v9999 might not contain configurations/dependencies/... required by latest Froxlor commits
    - e.g. v9999 / Froxlor v2.X (main branch): rspamd dependencies missing + untested
- Untested features:
    - lighttpd (sry deprecated, anyone actually using + got time to test?)
    - PowerDNS with BIND backend

# Usage
1. Read this document from top to bottom without actually applying any changes to any system
   - Why? It might save you a lot of time in the end ;)
2. Sync main repo and emerge `eselect-repository`, `git`
	```
	emerge --sync && emerge -avj --noreplace app-eselect/eselect-repository dev-vcs/git
	```
3. Add repository
	```
	eselect repository add froxlor git https://github.com/sro0/Gentoo-Ebuild.git
	```
4. Sync Froxlor ebuild repository
	```
	emaint sync --repo froxlor
	```
5. Add `www-apps/froxlor`, `sys-auth/libnss-extrausers`, `net-analyzer/goaccess` to accepted keywords
	```
	echo ">=www-apps/froxlor-2.1.0 **" >> /etc/portage/package.accept_keywords/froxlor
	echo ">=sys-auth/libnss-extrausers-0.6 **" >> /etc/portage/package.accept_keywords/froxlor
	echo "<net-analyzer/goaccess-9999 **" >> /etc/portage/package.accept_keywords/froxlor
	```
6. Emerge Froxlor
	```
	emerge -avj www-apps/froxlor
	```
    - adjust default USE flags of Froxlor ebuild if you want to
    - might require additional USE changes (e.g. use `emerge --autounmask-write ...`, `dispatch-conf` or manually add required USE changes to e.g. `/etc/portage/package.use/froxlor`)
7. Proceed with installation according to ebuild output in console
     - Run `dispatch-conf` to apply required config changes (ebuild comes with default configs to make webinstaller work)
     - Start/restart required services (e.g. apache, php-fpm, mariadb, ... depending on your USE flags)
     - continue with: https://docs.froxlor.org/latest/general/installation/tarball.html#_3-create-privileged-database-user, webinstaller, service configuration, ...

# Misc

## PHP USE flags
- This ebuild only ensures basic USE flags for PHP in order to make Froxlor work
- You might consider adding these too:
    - `argon2` (better password hashing with Froxlor)
    - `pcntl` (parallel execution of jobs with Froxlor)
- Manually emerge `dev-php/pecl-gnupg` for encrypted data dump support with Froxlor

## Feedback / Contribution / ...
- YES PLEASE
- Git branches you might like:
    - https://github.com/sro0/Gentoo-Ebuild/tree/dev (dev for ebuild)
    - https://github.com/sro0/Froxlor/tree/gentoo_xml (.xml dev for Gentoo)
- How to contribute:
    - Default GitHub stuff (Issue, Pull Request, ...)
    - PM me on Discord zer0t / zer0t#9267 (Froxlor development channel might be another possibility)
