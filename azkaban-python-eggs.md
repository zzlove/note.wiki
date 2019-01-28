azkaban运行impala-shell时报错如下
Permission denied: '/root/.python-eggs'
The Python egg cache directory is currently set to:/root/.python-eggs

解决方案：
vi /etc/profile
export PYTHON_EGG_CACHE=/data/.python-eggs
source /etc/profile
重启azkaban exec web服务