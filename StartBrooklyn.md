
Git homepage
- https://github.com/apache/incubator-brooklyn

Download
- https://repository.apache.org/content/repositories/releases/org/apache/brooklyn/

Download Direct Link
- https://repository.apache.org/content/repositories/releases/org/apache/brooklyn/brooklyn-dist/0.8.0-incubating/brooklyn-dist-0.8.0-incubating-dist.tar.gz

Installation & launch
``` bash
$ sudo apt-get install default-jre
$ tar xvzf brooklyn-dist-0.8.0-incubating-dist.tar.gz
$ cd brooklyn-dist-0.8.0-incubating/
$ bin/brooklyn launch
```


Configure
- Access web: http://localhost:8081
- custom config example: https://brooklyn.apache.org/v/latest/start/brooklyn.properties
```
$ vi ~/.brooklyn/brooklyn.properties // use the sample config
```


Further
- Operation UserGuide : https://brooklyn.apache.org/v/latest/ops/index.html
- AWS: http://www.activestate.com/blog/2015/05/using-apache-brooklyn-stackato
- Openstack: https://www.mail-archive.com/dev@brooklyn.incubator.apache.org/msg04320.html
