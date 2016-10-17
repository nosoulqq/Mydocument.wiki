# kubectl install on windows&rhel

## Windows:

https://github.com/eirslett/kubectl-windows


###go环境的准备
通过MSI方式安装：
下载：
https://golang.org/dl/
install guide:
https://golang.org/doc/install


我的实际目录是c:\Go
也请用你实际的目录替换文档中的对应部分

Configuring kubectl to use a remote kubernetes cluster

官方文档指导如何操作：
`cd C:\users\yourusername (Or wherever your %HOME% directory is)`
`mkdir .kube`
`cd .kube`
`touch config`
Edit the config file with your editor of choice - notepad for example.

rancher环境中获得配置文件内容：
go to Kubernetes -> kubectl. Click on Generate Config to generate the necessary kube/config_file that you can download and add to your local directory.

注意windows的路径，，是$HOME\.kube\config

## kubectl rhel installation：

参考https://coreos.com/kubernetes/docs/latest/configure-kubectl.html
curl -O https://storage.googleapis.com/kubernetes-release/release/v1.3.6/bin/linux/amd64/kubectl
在实验环境的机器上下载不下来，在本地下载后上传到实验的机器
`chmod +x kubectl`
`mv kubectl /usr/local/bin/kubectl`

配置：
`mkdir ~/.kube`
`cd ~/.kube;vi config`
到rancher上复制配置文件并粘贴到config文件中

测试：
`kubectl version
Client Version: version.Info{Major:"1", Minor:"3", GitVersion:"v1.3.6", GitCommit:"ae4550cc9c89a593bcda6678df201db1b208133b", GitTreeState:"clean", BuildDate:"2016-08-26T18:13:23Z", GoVersion:"go1.6.2", Compiler:"gc", Platform:"linux/amd64"}
Server Version: version.Info{Major:"1", Minor:"2+", GitVersion:"v1.2.4-rancher9", GitCommit:"4ed40fd4eaa5717b11406f34206308fdf6ad4651", GitTreeState:"clean", BuildDate:"", GoVersion:"", Compiler:"", Platform:""}`
`kubectl get pod
NAME                                       READY     STATUS    RESTARTS   AGE
mywebservice-deployment-3208086093-3di79   1/1       Running   0          2d
mywebservice-deployment-3208086093-h0t0w   1/1       Running   0          2d
mywebservice-deployment-3208086093-y2bvr   1/1       Running   0          2d`



