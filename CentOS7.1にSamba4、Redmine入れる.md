# CentOS7.1にSamba4、Redmine入れる
## vagrantのbento/centos-7.1をベースにする
```
$ vagrant init bento/centos-7.1
$ vagrant up
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Box 'bento/centos-7.1' could not be found. Attempting to find and install...
    default: Box Provider: virtualbox
    default: Box Version: >= 0
==> default: Loading metadata for box 'bento/centos-7.1'
    default: URL: https://atlas.hashicorp.com/bento/centos-7.1
==> default: Adding box 'bento/centos-7.1' (v2.2.2) for provider: virtualbox
    default: Downloading: https://atlas.hashicorp.com/bento/boxes/centos-7.1/versions/2.2.2/providers/virtualbox.box
==> default: Successfully added box 'bento/centos-7.1' (v2.2.2) for 'virtualbox'!
==> default: Importing base box 'bento/centos-7.1'...
==> default: Matching MAC address for NAT networking...
==> default: Checking if box 'bento/centos-7.1' is up to date...
==> default: Setting the name of the VM: redmine-centos7_default_1467636232128_40501
==> default: Clearing any previously set network interfaces...
==> default: Preparing network interfaces based on configuration...
    default: Adapter 1: nat
==> default: Forwarding ports...
    default: 22 => 2222 (adapter 1)
==> default: Running 'pre-boot' VM customizations...
==> default: Booting VM...
==> default: Waiting for machine to boot. This may take a few minutes...
    default: SSH address: 127.0.0.1:2222
    default: SSH username: vagrant
    default: SSH auth method: private key
    default: Warning: Connection timeout. Retrying...
    default:
    default: Vagrant insecure key detected. Vagrant will automatically replace
    default: this with a newly generated keypair for better security.
    default:
    default: Inserting generated public key within guest...
    default: Removing insecure key from the guest if it's present...
    default: Key inserted! Disconnecting and reconnecting using new SSH key...
==> default: Machine booted and ready!
==> default: Checking for guest additions in VM...
==> default: Mounting shared folders...
    default: /vagrant => /Users/kuninet/redmine-centos7
kuninet-no-Mac-mini:redmine-centos7 kuninet$
```

## ひとまず、update
```
$ vagrant ssh
Last login: Mon Jul  4 12:44:30 2016 from 10.0.2.2
[vagrant@localhost ~]$
[vagrant@localhost ~]$ cat /etc/hostname
localhost.localdomain
[vagrant@localhost ~]$ sudo yum update

```
## Samba4インストール
https://wiki.samba.org/index.php/Setup_a_Samba_Active_Directory_Domain_Controller
### 関連ライブラリインストール
  - 参考
    https://wiki.samba.org/index.php/Operating_system_requirements/Dependencies_-_Libraries_and_programs#Red_Hat_Enterprise_Linux_.2F_CentOS_.2F_Scientific_Linux
```
# yum install perl gcc attr libacl-devel libblkid-devel \
    gnutls-devel readline-devel python-devel gdb pkgconfig \
    krb5-workstation zlib-devel setroubleshoot-server libaio-devel \
    setroubleshoot-plugins policycoreutils-python \
    libsemanage-python perl-ExtUtils-MakeMaker perl-Parse-Yapp \
    perl-Test-Base popt-devel libxml2-devel libattr-devel \
    keyutils-libs-devel cups-devel bind-utils libxslt \
    docbook-style-xsl openldap-devel autoconf python-crypto pam-devel
```

### Sambaはソースからビルドする
  - CentOSやRehhat系ははソースからビルドする必要がある模様
  - 参考
  https://wiki.samba.org/index.php/Build_Samba_from_source
```
$ wget https://download.samba.org/pub/samba/stable/samba-4.4.4.tar.gz
$ tar -zxvf samba-4.4.4.tar.gz
$ cd samba-4.4.4
$ ./configure
$ make
  :
  Waf: Leaving directory `/home/vagrant/samba-4.4.4/bin'
  'build' finished successfully (15m27.821s)
$ make test
$ sudo make install
  :
  'install' finished successfully (4m6.587s)
```
### このあたりで、スナップショットを...
```
$ vagrant snapshot take cantos7.1-samba-build
Taking snapshot cantos7.1-samba-build
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Snapshot taken. UUID: xxxxxxxxxx

$ vagrant snapshot list
Listing snapshots for 'default':
   Name: cantos7.1-init (UUID: xxxxxxxxx)
      Name: cantos7.1-samba-build (UUID: xxxxxx) *
```

### ホスト名を設定
```
/etc/sysconfig/network
　HOSTNAME=dcsrv01
```

```
/etc/hostname
  dcsrv01
```

```
/etc/resolv.conf
  nameserver 127.0.0.1
```

```
/etc/hosts
127.0.0.1	dcdcsrv01
#127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
#::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
```


## 参考
http://www.unix-power.net/centos7/samba4_install.html
http://qiita.com/umchifre/items/502e155857613a9b50b4
http://orebibou.com/2015/03/centos-7とsamba4で自宅用active-directory-domain-controller-ad-dcを構築する①-インスト/