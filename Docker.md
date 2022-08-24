# Docker for Ryzentosh

打开终端，输入命令：

```bzsh
$ brew install virtualbox
$ brew install minikube docker
```

重启系统

继续输入命令：

```bash
$ minikube start --driver=virtualbox --keep-context	# 请耐心等待命令执行完毕，有可能需要配Proxy
$ brew install docker-compose
$ hash && rehash
$ docker-compose version
Docker Compose version 2.10.0
```

参考：https://gist.github.com/slykar/e92732be9bf81a71e08068245656d70e?permalink_comment_id=4105556#gistcomment-4105556

