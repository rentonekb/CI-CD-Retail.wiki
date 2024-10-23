1. Установка Doker 
https://docs.docker.com/engine/install/ubuntu/
2. Добавление docker в docker swarm manager 
 docker swarm init
3. Запуск docker с использованием сертификатов
/var/lib/docker/swarm/certificates/
**nano /lib/systemd/system/docker.service**
[Service]
Type=notify
# the default is not to use systemd for cgroups because the delegate issues still
# exists and systemd currently does not support the cgroup feature set required
# for containers run by docker
ExecStart=/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock **\**
        **-H tcp://0.0.0.0:2376 \**
        **--tlsverify \**
        **--tlscacert=/var/lib/docker/swarm/certificates/swarm-root-ca.crt \**
        **--tlscert=/var/lib/docker/swarm/certificates/swarm-node.crt \**
        **--tlskey=/var/lib/docker/swarm/certificates/swarm-node.key**
ExecReload=/bin/kill -s HUP $MAINPID
TimeoutStartSec=0
RestartSec=2
Restart=always
