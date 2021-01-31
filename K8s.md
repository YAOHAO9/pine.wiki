## K8s

```bash
# 添加repo
helm repo add myrepo https://yaohao9.github.com/helm-chart
# 拉取chart
helm pull myrepo/pine
# install 或者解压后修改再install
helm install pine pine-x.x.x.tgz

# 这只是一个pine cluster在k8s上部署的一个模板，具体需要根据实际情况做相应的调整，不过我相信这个模板已经可以解决你90%的问题了^_^.
```