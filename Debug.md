## adb

### adb command

- first you have to check you have an executable `adb`

If you use OS X and Android Studio, you can find it at the following location.

```bash
${HOME}/Library/Android/sdk/platform-tools/adb
```

- Include adb to `PATH` environment variable.

In your `.envrc` or `bash_profile`

```bash
export PATH="${PATH}:${HOME}/Library/Android/sdk/platform-tools"
```


### login to android terminal.

#### check your device list

```bash
$ adb devices
List of devices attached
P3P7N17622001685	device
```

#### login

```
# use the ID you got at previous step.
$ adb -s P3P7N17622001685 shell
```

#### project specific

```
$ run-as com.ttvnp.ttj_asset_android_client.simple.testnet
$ ls -l
total 64
drwxrwx--x 2 u0_a128 u0_a128 4096 2017-11-18 07:03 cache
drwxrwx--x 2 u0_a128 u0_a128 4096 2017-11-16 10:38 databases
drwxrwx--x 3 u0_a128 u0_a128 4096 2017-11-13 21:44 files
drwxrwx--x 2 u0_a128 u0_a128 4096 2017-11-16 10:39 shared_prefs
```

##### connect to sqlite database

```
$ cd databases/
$ sqlite3 com.ttvnp.ttj_asset_android_client.simple.testnet.orma.db
sqlite> select name from sqlite_master where type = 'table';
android_metadata
orma_schema_diff_migration_2
sqlite_sequence
OtherUserEntity
UserEntity
UserTransactionEntity
DeviceEntity
AppEntity
BalanceEntity
orma_migration_steps
```


