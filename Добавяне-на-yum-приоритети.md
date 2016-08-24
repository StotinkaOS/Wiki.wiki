Става чрез редактиране на *.repo файловете във /etc/yum.repos.d/ (директорията където се съхраняват всички хранилища), като добавите priority= следващ от число от 1 до 99. Като най-голям приоритет има най-малкото число. По този начин пакети от хранилища с малък приоритет, не могат да презаписват пакети от хранилища с по висок приоритет , дори хранилището да съдържа по нова версия пакет.

Пример с @base хранилището на CentOS, или /etc/yum.repos.d/CentOS-Base.repo :

```
# CentOS-Base.repo
#
# The mirror system uses the connecting IP address of the client and the
# update status of each mirror to pick mirrors that are updated to and
# geographically close to the client.  You should use this for CentOS updates
# unless you are manually picking other mirrors.
#
# If the mirrorlist= does not work for you, as a fall back you can try the 
# remarked out baseurl= line instead.
#
#

[base]
name=CentOS-$releasever - Base
mirrorlist=http://mirrorlist.centos.org/?release=$releasever&arch=$basearch&repo=os&infra=$infra
#baseurl=http://mirror.centos.org/centos/$releasever/os/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
priority=1
```

Ние препоръчваме да се даде най голям приоритет "priority=1" на следните хранилища **[base], [updates], [extras] ...** .

Ето как биха изглеждали всички активирани хранилища с добавени приоритети в StotinkaOS 7 .

```
priority = 1 [base]
priority = 1 [extras]
priority = 1 [updates]
priority = 2 [StotinkaOS-Base]
priority = 2 [StotinkaOS-Wine]
priority = 10 [elrepo]
priority = 10 [epel]
priority = 20 [virtualbox]
priority = 20 [playonlinux]
priority = 20 [google-chrome]
```
