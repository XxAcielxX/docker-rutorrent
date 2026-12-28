# Changelog

## v5.3.30-a01
### Changes
* Update ruTorrent from 5.3.29 to 5.3.30 by @crazy-max in #639

## v5.3.29-a01
### Changes
* Update to `ruTorrent v5.3.29` in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/630
* Update to `rTorrent and libTorrent  0.16.29` in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/629

### Base Image
* Allow selecting the ruTorrent profile for plugin initialization by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/626
* Update curl from 8.23.0 to 8.24.0 in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/633
* Update unrar from 7.3.2 to 7.3.3 in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/635
* Alpine Linux 3.25 in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/631

>[!IMPORTANT]
>This release updates PHP to 8.5.14 to address multiple security vulnerabilities. See the [PHP security announcement](https://www.php.net/archive/2026.php#2026-12-17-1) for details.
>
> Pull the updated image and recreate your containers to apply the fixes.

## v5.3.25-a01
### Changes
* Update to `ruTorrent v5.3.25` in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/625

## Base Image
* Update unrar to 7.3.2 in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/621
* Update geoip2/geoip2 to 3.5.0 in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/620

## v5.3.23-a01
> [!WARNING]
> `RT_LOG_LEVEL` is no longer supported. Replace it with `RT_LOG_GROUPS`, a comma-separated list of log groups (default: `errors,events`). The new groups are independent, so old log levels cannot be carried over directly.
>
> If `/data/rtorrent/.rtorrent.rc` contains logging directives using removed groups such as `info`, `warn`, or `storage`, update them before upgrading or rTorrent will fail to start. For example, replace `log.add_output = "info","log"` with separate entries for `"errors","log"` and `"events","log"`.

### Changes
* Updater to `ruTorrent v5.3.23` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/618
* Update to `rTorrent and libTorrent v0.16.28` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/618

### Base Image
* Show rTorrent log lines in docker logs at once by @noctuum in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/616
* Build UnRAR from source and update to 7.2.7 by @noctuum in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/615

## v5.3.18-a02
> [!IMPORTANT]
>This release disables PHP session upload progress tracking (`session.upload_progress.enabled=0`) as a precaution against CVE-2026-115560.
>
> This vulnerability can allow remote code execution under an unusual combination of PHP configuration and application behavior. Disabling this feature applies PHP's recommended mitigation until a fix is available. See the [PHP advisory](https://www.php.net/archive/2026.php#2026-10-23-1) for details.
>
> Pull the updated image and recreate your containers to apply the mitigation.

### Base Image
* Disable PHP session upload progress tracking by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/613

## v5.3.18-a01
> [!IMPORTANT]
> This release is built with the Alpine image with PHP 8.5.12.
>
> PHP 8.5.12 fixes CVE-2026-109618 and CVE-2026-109619, two critical vulnerabilities that can allow remote code execution without authentication. These affect PHP installations serving web requests, including PHP-FPM used by this image. See the [PHP security advisory](https://www.php.net/archive/2026.php#2026-10-21-5) for details.
>
> Pull the updated image and recreate your containers to apply the fixes.

### Fixes
* [#24](https://github.com/XxAcielxX/docker-rutorrent/pull/24) - Fix replacement expression for alpine linux busybox sed

### Changes
* Update to `ruTorrent v5.3.18` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/608
* Update to `rTorrent and libtorrent v0.16.25` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/601

### Base Image
* Migrate to native s6-overlay v3 services by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/603
* Remove the unused `dhclient` dependency by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/604
* Update `curl to 8.23.0` and `c-ares to 1.34.9` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/609
* ruTorrent: option to configure HTTPS certificate verification by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/601
ruTorrent: prevent serving private directories and test files by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/601
Alpine Linux 3.24 and PHP 8.5 by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/602

## v5.3.16-a01
### Changes
* Update to `ruTorrent v5.3.16` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/601
* Update to `rTorrent and libtorrent v0.16.25` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/601 

### Base Image
* ruTorrent: option to configure HTTPS certificate verification by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/601
* ruTorrent: prevent serving private directories and test files by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/601
* Alpine Linux 3.24 and PHP 8.5 by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/602

## v5.3.14-a02
### Fixed
* [#23](https://github.com/XxAcielxX/docker-rutorrent/issues/23) - sed replacement expression for `topDirectory` in `Dockerfile`

## v5.3.14-a01
### Changes
* Update to `ruTorrent v5.3.14` by @ToshY in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/592
* Update to `rTorrent and libTorrent v0.16.22` by @ToshY in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/592

### Base Image
* Force s6 to use SIGINT for rTorrent graceful shutdown by @mrkmrtns in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/589
* Make Nginx worker processes configurable by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/594

## v5.3.12-a01
### Changes
* Update to `ruTorrent v5.3.12` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/584
* Update to `rTorrent and libTorrent v0.16.20` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/584

### Base Image
* Update to `curl v8.21.0` and `c-ares v1.34.8` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/585

## v5.3.7-a02
### Base Image
* Fix rTorrent WAN IP startup option by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/573

## v5.3.7-a01
> [!WARNING]
> Existing users should check `/data/rtorrent/.rtorrent.rc` after upgrading. The container only creates this file on first startup, so older persisted configs will not automatically receive the [template](https://github.com/crazy-max/docker-rtorrent-rutorrent/blob/master/rootfs/tpls/.rtorrent.rc) changes that remove deprecated rTorrent commands such as `schedule2`, `execute2`, `encoding.add`, and `log.xmlrpc`. Update the existing config to match the new template, or remove it before startup if you want the default config regenerated. 

### Changes
* Update to `ruTorrent v5.3.7` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/570
* Update to `rTorrent and libTorrent v0.16.17` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/570

### Base Image
* Add rutorrent-env-check helper script by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/570
* Fixed ruTorrent plugin routes that use PHP PATH_INFO by @rodriciru in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/574

## v5.3.1-a01
### Changes 
* Update to `ruTorrent v5.3.1` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/538
* Update to `rTorrent and libTorrent v0.16.10` byby @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/538

### Base Image
* Vendor GeoIP2 ruTorrent plugin and drop legacy PHP GeoIP extension by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/529
* update curl to v8.19.0 and c-ares to v1.34.6 by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/528

## v5.2.10-a05
### Base Image
* Use `dht.override_port.set` for `RT_DHT_PORT` by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/514
* Remove explicit rTorrent bind address workaround by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/515

## v5.2.10-a04
### Changes
* Update to `rTorrent v0.16.7` by @djerfy

### Base Image
* libTorrent v0.16.7 by @djerfy in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/500 https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/510
* Make rTorrent session fdatasync configurable to reduce periodic stalls by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/511
* Apply ruTorrent patches from https://github.com/Novik/ruTorrent/pull/2989 to fix deprecated rTorrent commands by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/498
* Add a 10 seconds delay before initializing ruTorrent plugins by @Superpiffer in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/499
* Release image is now built and signed using [Docker Github Builder](https://github.com/docker/github-builder-experimental) by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/501 https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/502 https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/504

## v5.2.10-a03
### Changes
* Update to `rTorrent v0.16.5` by @djerfy

### Base Image
* libTorrent to v0.16.5 by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/494

## v5.2.10-a02
### Changes
* Update to `rTorrent v0.16.4` by @stickz

### Base Image
* libTorrent to v0.16.4 by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/490
* Align ruTorrent configuration with upstream by @crazy-max in #491
  * `httpUserAgent` default value updated
  * `pluginMinification` handling 
  * `RU_PLUGIN_MINIFICATION` env var
  * `throttleMaxSpeed` set to `327625*1024` due to limitation in libtorrent `ResourceManager::set_max_upload_unchoked`
  * `::1` added to the list of local interfaces
* Install libsigc++ from alpine repo and update to 3.6.0 by @crazy-max in #486
* Update curl to 8.17.0 by @crazy-max in #487 
* DumpTorrent v1.7.0 by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/475

## v5.2.10-a01
### Changes
* Update to `ruTorrent v5.2.10` by @stickz
* Update to `rTorrent v0.15.5` by @stickz

### Base Image
* Update to `Alpine Linux 3.22` and `PHP v8.4` by @stickz in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/461 

## v5.2.9-a01
### Changes
* Update to `ruTorrent v5.2.9` by @stickz
* Update to `rTorrent v0.15.4` by @stickz

### Base Image
* Update to `cURL v8.14.1` by @stickz in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/457

## v5.2.8-a01
### Changes
* Update to `ruTorrent v5.2.8` by @stickz

### Base Image
* rTorrent patch fixing memory access issues by @stickz in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/451

## v5.2.6-a01
### Changes
* Update to `ruTorrent v5.2.6` by @stickz

### Base Image
* Switch back to [rakshasa/rtorrent](https://github.com/rakshasa/rtorrent) and update to v0.15.3 by @stickz in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/439
* Update c-ares to 1.34.5 and cURL to 8.12.1 by @stickz in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/440
* Fix missing image labels by @crazy-max in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/444

## v5.1.7-a01
### Changes
* Update to `ruTorrent v5.1.7` by @stickz

## v5.1.5-a02
### Changes
* Update to `rTorrent v7.2` by @stickz

## v5.1.5-a01
### Changes
* Update to `ruTorrent v5.1.5` by @stickz
* Update to `rTorrent v7.1` by @stickz

### Base Image
* Alpine Linux 3.21 by @stickz in ([417](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/417))
* PHP 8.3 by @stickz in ([416](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/416))
* Update c-ares to 1.34.4 and cURL to v8.11.1 by @stickz in ([415](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/415))
* Properly build cURL with LTO by @stickz in ([411](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/411))

## v5.1.1-a01
### Changes
* Update to `ruTorrent v5.1.1` by @stickz

### Base Image
* Update to `curl v8.11.0` and `c-ares v1.34.3` by @stickz in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/406

## v5.1.0-a01
### Changes
* Update to `ruTorrent v5.1.0` by @stickz
* Update to `rTorrent v6.1` by @stickz

## v4.3.6-a01
### Changes
* Update to `ruTorrent v4.3.6` by @stickz
* Update to `rTorrent v6.0` by @stickz

## v4.3.5-a02
### Changes
* Update to `rTorrent v5.1` by @stickz

## v4.3.5-a01
### Changes
* Update to `ruTorrent v4.3.5`
* Update to `rTorrent v4.0`

### Base Image
* rTorrent: Optimize session saving for new torrents by @stickz in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/368
* rTorrent: Add disk space pre-allocation environment variable by @stickz in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/367
* Upgrade to c-ares 1.31 by @stickz in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/369
* Upgrade mktorrent build script by @stickz in https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/366

## v4.3.3-a01
### Changes
* Update to `ruTorrent v4.3.3`
* Update to `rTorrent v3.2`

### Base Image
* rTorrent: schedule torrent session save as background task by @stickz in ([358](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/358))

## v4.3.2-a01
### Changes
* Update to `ruTorrent v4.3.2`
* Update to `rTorrent v3.1`

### Base Image
* Switch to rTorrent stickz repo ([347](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/347))
* Disable listening for IPv6 on nginx ([349](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/349))

## v4.3.1-a01
### Changes:
* Update to `ruTorrent v4.3.1`

### Base Image:
* Disallow ruTorrent `httprpc` core plugin removal ([346](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/346))

## v4.3.0-a02
### Fixes:
* [#17](https://github.com/XxAcielxX/docker-rutorrent/issues/17) - Error in option file: `/etc/rtorrent/.rtlocal.rc:48`

###  Base Image:
* Set `useInternalHybrid` ruTorrent setting to `true` ([341](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/341))
* Fix missing changes in `.rtlocal.rc` ([338](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/338))

## v4.3.0-a01
### Changes:
* Update to `ruTorrent v4.3.0`

### Base Image:
* rTorrent: Add TCP socket configurations ([322](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/322))
* Add php82-fileinfo package ([325](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/325))
* rTorrent: Set of patches to fix memory leaks ([308](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/308))
* rTorrent: Fix memory access crash ([310](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/310))

## v4.2.9-a03
### Base Image:
* rTorrent: tracker scrape feature patch ([288](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/288))
* Alpine Linux 3.19 and PHP 8.2 ([297](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/297))
* cURL 8.5.0, c-ares 1.24.0 ([295](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/295))
* UDNS support ([303](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/303))

## v4.2.9-a02
### Base Image:
* rTorrent patches
  * Avoid stack overflow for lockfile buffer
  * Increase maximum SCGI request to 16MB
  * Fix saving session files
  * Fix a common rtorrent xml-rpc crash when trying to queue an invalid task
  * Resolve xmlrpc logic crash
* libtorrent patches
  * Allow 10 gigabit speed throttles

## v4.2.9-a01
### Changes:
* Update to ruTorrent v4.2.9

## v4.2.6-a01
### Changes:
* Update to ruTorrent v4.2.6

### Base Image:
* Alpine Linux 3.18 ([258](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/258))

## v4.1.5-a02
### Base Image:
* Improve session saving in rTorrent ([242](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/242))

## v4.1.5-a01
### Changes:
* Update to ruTorrent v4.1.5
* Fixes a bunch of bugs with RSS Feeds, torrent deletion and caching issues. Removes deprecated options from configuration.

### Base Image:
* Optimize cURL build ([239](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/239))
* Add `php81-dom` extension ([237](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/237))

## v4.1.3-a01
### Changes:
* Update to ruTorrent v4.1.3 ([235](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/235))

### Fixes/Improvements:
* v4.1: Improves support for RSS feeds, adds multi-label select feature and icon upload feature. Optimizes speed, traffic and CPU graph rendering. Fixes a few minor bugs with the web interface.
https://github.com/Novik/ruTorrent/releases/tag/v4.1
* v4.1.1: Fixes an issue with removing packages from system after installation.
https://github.com/Novik/ruTorrent/releases/tag/v4.1.1
* v4.1.2: Critical bugs are resolved, which cause the web interface to fail to load.
https://github.com/Novik/ruTorrent/releases/tag/v4.1.2
* v4.1.3: Fixes an issue with the RSS context menu not displaying when the rssurlrewrite plugin is enabled.
https://github.com/Novik/ruTorrent/releases/tag/v4.1.3 

## v4.0.4-a01
### Changes:
* Update to ruTorrent v4.0.4
 
### Base Image:
* Fix RU_REMOVE_CORE_PLUGINS defaults ([230](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/230))
* Remove erase data workaround ([229](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/229))
* Improve watch directory support ([219](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/219))

## v4.0.2-a01
### Base Image:
* 4.0.2-hotfix in https://github.com/XxAcielxX/docker-rutorrent/pull/10 

## v4.0.1-a03
### Fixes:
* Fixed `03-config.sh` init failed error (#8)

## v4.0.1-a02
### Base Image:
* Set `$localHostedMode` = true ([215](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/215)) 

## v4.0.1-a01
### Base Image:
* ruTorrent v4.0.1-hotfix

## v4.0-a01
### Changes:
* [[d3e2789](https://github.com/XxAcielxX/docker-rutorrent/commit/d3e27891bec7d47c62ceded1b0599cd8034f9154)] Added GHCR Image support. You can now pull image from `ghcr.io` also.

### Base Image:
* ruTorrent v4.0-stable ([208](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/208))
* Update GeoIP2 ruTorrent plugin ([211](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/211))
* Fix nginx logs folder perms ([207](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/207)) 

## v3.10-a10
### Notice:
* Users updating from version `v3.10-a09` and below please read ([#5](https://github.com/XxAcielxX/docker-rutorrent/issues/5))

### Changes:
* Streamlined bootstrapping of `.rtorrent.rc` from base image, rather than providing a custom version.

### Base Image:
* Fix PHP version in .rtlocal.rc ([204](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/204))
* Make rtorrent and libtorrent with -O2 -flto ([202](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/202))
* Install nginx and webdav module from Alpine repo ([200](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/200))
* Fix xmlrpc-c build configuration ([198](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/198))
* Set S6_KILL_GRACETIME to 10 seconds ([171](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/171))
* Alpine Linux 3.17 ([195](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/195))
* PHP 8.1 ([195](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/195))
* GeoIP2 PHP extension 1.3.1 ([195](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/195))
* Nginx 1.22.1 ([195](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/195))

## v3.10-a09
### Base Image:
* Fix unrar not available since alpine 3.15 ([161](https://github.com/crazy-max/docker-rtorrent-rutorrent/pull/161))

## v3.10-a08
### Base Image:
* Fix GeoIP2 ruTorrent plugin ([159](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/159))

## v3.10-a07
### Base Image:
* Opt-in `WAN_IP` and add `WAN_IP_CMD` env var ([150](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/150), [153](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/153))
* Check plugins existence ([155](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/155))
* Option to disable Nginx access log ([154](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/154))
* Alpine Linux 3.15 ([151](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/151))

## v3.10-a06
### Fixed:
* ([#2](https://github.com/XxAcielxX/docker-rutorrent/issues/2)) - When removing only torrent, data was also being deleted.

## v3.10-a05
### Base Image:
* Update dependencies ([117](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/117))
* Alpine Linux 3.14 ([116](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/116))

## v3.10-a04
### Base Image:
* Add `AUTH_DELAY` env var ([109](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/109))
* Add `XMLRPC_SIZE_LIMIT` env var ([107](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/107))
* Add `posix` PHP extension ([102](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/102))
* `ifconfig.me` as fallback for automatic WAN_IP determination ([96](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/96))

## v3.10-a03
### Base Image:
* Initialize ruTorrent plugins ([74](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/74))
* Allow ports customization ([73](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/73))

## v3.10-a02
### Fixed:
* `sed -i -e` in Dockerfiles for `/downloads{completed,temp}` directories creating bug

### Base Image:
* Add `findutils` package ([67](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/67))

## v3.10-a01
### Base Image:
* arm64v8 fix, [alpine-s6](https://github.com/crazy-max/docker-alpine-s6/) 3.12-2.2.0.3 ([1](https://github.com/crazy-max/docker-rtorrent-rutorrent/issues/61))
* cURL 7.68.0

### Known Bug(s):
* `/downloads{completed,temp}` are still being created
