# Installation

Install dependencies:

```
sudo apt install php7.2-cli php7.2-curl
```

Install Arcanist:

```
mkdir -p /opt/phacility
cd /opt/phacility 
git clone https://github.com/phacility/libphutil.git
git clone https://github.com/phacility/arcanist.git
```

Add Arcanist to the $PATH and reboot:

```
cat /etc/profile.d/phacility.sh 
export PATH=$PATH:/opt/phacility/arcanist/bin
```

# Workflow

* Associate the local LLVM source tree clone with your account on Phabricator:

```
cd /to/llvm/clone/path
arc install-certificate
```

and/or:

```
cd /to/clang/clone/path
arc install-certificate
```

* Show my currently active patches under review:

```
arc list
```

* Load a patch being under revision in Phabricator:

```
arc patch D56925
```

* Commit an update to the patch branch and publish it as an update in Phabricator:

```
arc diff --update D56925
```
