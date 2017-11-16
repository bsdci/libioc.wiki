| feature    | python-iocage | iocage_legacy (UCL) | libiocage |
|------------|---------------|---------------------|-----------|
| activate   | Yes           | Yes                 | Yes       |
| cap        | No            | Yes                 | No        |
| chroot     | Yes           | Yes                 | No        |
| clean      | Yes           | Yes                 | No        |
| clone      | Yes           | Yes                 | No        |
| console    | Yes           | Yes                 | Yes       |
| create     | Yes           | Yes                 | Yes       |
| deactivate | No            | Yes                 | No        |
| defaults   | No            | Yes                 | No        |
| destroy    | Yes           | Yes                 | Yes       |
| df         | Yes           | Yes                 | No        |
| exec       | Yes           | Yes                 | Yes       |
| export     | Yes           | Yes                 | No        |
| fetch      | Yes           | Yes                 | Yes       |
| fstab      | Yes           | No                  | Yes       |
| fetch      | Yes           | Yes                 | Yes       |
| get        | Yes           | Yes                 | Yes       |
| help       | No            | Yes                 | No        |
| import     | Yes           | Yes                 | No        |
| init-host  | No            | Yes                 | No        |
| inuse      | No            | Yes                 | No        |
| limits     | No            | Yes                 | No        |
| list       | Yes           | Yes                 | Yes       |
| migrate    | Yes           | No                  | No        |
| package    | Yes           | Yes                 | Yes       |
| promote    | No            | Yes                 | No        |
| rcboot     | No            | Yes                 | No        |
| rcshutdown | No            | Yes                 | No        |
| record     | No            | Yes                 | No        |
| reset      | No            | Yes                 | No        |
| restart    | Yes           | Yes                 | Yes       |
| rollback   | Yes           | Yes                 | No        |
| runtime    | No            | Yes                 | No        |
| set        | Yes           | Yes                 | Yes       |
| show       | No            | Yes                 | No        |
| snaplist   | Yes           | Yes                 | No        |
| snapremove | Yes           | Yes                 | No        |
| snapshot   | Yes           | Yes                 | No        |
| start      | Yes           | Yes                 | Yes       |
| stop       | Yes           | Yes                 | Yes       |
| uncap      | No            | Yes                 | No        |
| update     | Yes           | Yes                 | No        |
| upgrade    | Yes           | Yes                 | No        |
| version    | No            | Yes                 | No        |

## Iocage Versions --help output

#### iocage_legacy 1.7.4 (2016/02/17)
- UCL configuration
- Branch: develop
```
usage:
  iocage activate ZPOOL
  iocage cap UUID|TAG
  iocage chroot UUID|TAG [command]
  iocage clean [-a|-r|-j]
  iocage clone UUID|TAG [UUID|TAG@snapshot] [property=value]
  iocage console UUID|TAG
  iocage create [-b|-c|-e] [release=RELEASE] [pkglist=file] [property=value]
  iocage deactivate ZPOOL
  iocage defaults
  iocage destroy [-f] UUID|TAG
  iocage df
  iocage exec [-u username | -U username] UUID|TAG|ALL command [arg ...]
  iocage export UUID|TAG
  iocage fetch [release=RELEASE | ftphost=ftp.hostname.org | ftpdir=/dir/ |
                ftpfiles="base.txz doc.txz lib32.txz src.txz"]
  iocage get property|all UUID|TAG
  iocage help
  iocage import UUID [property=value]
  iocage init-host IP ZPOOL
  iocage inuse UUID|TAG
  iocage limits [UUID|TAG]
  iocage list [-t|-r]
  iocage package UUID|TAG
  iocage promote UUID|TAG
  iocage rcboot
  iocage rcshutdown
  iocage record start|stop UUID|TAG
  iocage reset UUID|TAG|ALL
  iocage restart UUID|TAG
  iocage rollback UUID|TAG@snapshotname
  iocage runtime UUID|TAG
  iocage set property=value UUID|TAG
  iocage show property
  iocage snaplist UUID|TAG
  iocage snapremove UUID|TAG@snapshotname|ALL
  iocage snapshot UUID|TAG [UUID|TAG@snapshotname]
  iocage start UUID|TAG
  iocage stop UUID|TAG
  iocage uncap UUID|TAG
  iocage update UUID|TAG
  iocage upgrade UUID|TAG [release=RELEASE]
  iocage version | --version

  Hint:  you can use shortened UUIDs or TAGs interchangeably!

  e.g. for  adae47cb-01a8-11e4-aa78-3c970ea3222f
       use  adae47cb or just adae
#
```

#### python-iocage 0.9.9.1 08/01/2017
```
Usage: iocage [OPTIONS] COMMAND [ARGS]...

  A jail manager.

Options:
  --version  Show the version and exit.
  --help     Show this message and exit.

Commands:
  activate    Set a zpool active for iocage usage.
  chroot      Chroot to a jail.
  clean       Destroy specified dataset types.
  clone       Clone a jail.
  console     Login to a jail.
  create      Create a jail.
  destroy     Destroy specified jail(s).
  df          Show resource usage of all jails.
  exec        Run a command inside a specified jail.
  export      Exports a specified jail.
  fetch       Fetch a version of FreeBSD for jail usage or...
  fstab       Manipulate the specified jails fstab.
  get         Gets the specified property.
  import      Import a specified jail.
  list        List a specified dataset type, by default...
  migrate     Migrate all jails to the new jail format.
  pkg         Use pkg inside a specified jail.
  restart     Restarts the specified jails or ALL.
  rollback    Rollbacks the specified jail.
  set         Sets the specified property.
  snaplist    Show snapshots of a specified jail.
  snapremove  Remove specified snapshot of a jail.
  snapshot    Snapshots the specified jail.
  start       Starts the specified jails or ALL.
  stop        Stops the specified jails or ALL.
  update      Run freebsd-update to update a specified jail...
  upgrade     Run freebsd-update to upgrade a specified...
```

#### libiocage (https://github.com/iocage/libiocage/commit/e128741b0125b056eae05c03a9ab460179caffea)
```
Usage: iocage [OPTIONS] COMMAND [ARGS]...

  A jail manager.

Options:
  --version             Show the version and exit.
  -d, --log-level TEXT
  --help                Show this message and exit.

Commands:
  activate  Set a zpool active for iocage usage.
  console   Login to a jail.
  create    Create a jail.
  destroy   Destroy specified resource
  exec      Run a command inside a specified jail.
  fetch     Fetch a version of FreeBSD for jail usage or...
  get       Gets the specified property.
  list      List a specified dataset type, by default...
  rename    Rename a stopped jail.
  restart   Restarts the specified jails.
  set       Sets the specified property.
  start     Starts the specified jails or ALL.
  stop      Stops the specified jails or ALL.
```