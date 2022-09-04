```
docker run -d --name decision_tree_course --hostname decision_tree_course \
-p 8889:8889 \
-v ~/repository/github/decision_tree_course:/decision_tree_course \
-v ~/repository/github/volume/.bashrc:/root/.bashrc \
-v ~/repository/github/volume/.bash_KK:/root/.bash_KK \
-v ~/repository/github/volume/.ssh:/root/.ssh \
-v ~/repository/github/volume/gcp/auth.json:/gcp/auth.json \
-e VIRTUAL_ENV="NOK" -e CI="NO" ubuntu-20.04-python3.9:latest sleep infinity
```

```
apt update
apt upgrade
apt install bash-completion
echo "source /etc/profile.d/bash_completion.sh" >> ~/.bashrc
source ~/.bashrc
```