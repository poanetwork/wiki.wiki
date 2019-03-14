```
+---------------------+                  +-------------------------+
|                     |                  |                         |
|     local host      |     ansible      |       remote host       |   
|  (control machine)  +------------------>     (validator node)    |
|                     |                  |                         |
+---------------------+                  +-------------------------+
```

## I. Prerequisites of control machine

### Operating system
MacOS/Linux-based.

### SSH Keys
If you know what ssh keys are and how to generate a keypair for xDai validator, skip this section.

1. Check if you already have a keypair:
```bash
ls -la ~/.ssh
```
if you get error that directory does not exist or the directory is empty, you need to follow the instructions below. If you already have key pair, you can skip the rest of this section.

2. Generate new ssh key-pair
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
insert your email address there and a strong password. By default, keys will be saved to `~/.ssh/` and named `id_rsa` with your public key being `~/.ssh/id_rsa.pub`.

### Python
Check that you have python 2 version >= 2.6.5 or python 3 version >= 3.3 installed
```bash
python --version
```
if not - install it choosing appropriate binary from [here](https://www.python.org/downloads/)

### Ansible
1. Check that you have ansible version >= 2.3 installed
```bash
ansible --version
```
if not - follow [this guide](http://docs.ansible.com/ansible/latest/intro_installation.html) to install ansible. For example, you can use `pip` to do it:
```bash
sudo pip install ansible
```

2. Also, use `pip` to install the following python packages required by ansible:
```bash
sudo pip install boto
sudo pip install boto3
```

### Git
Check that you have git installed
```
git --version
```
if not - install it following instructions [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

## II. Node setup
  * you can create a node yourself with your favourite hosting provider (e.g. AWS/Azure/OVH/etc). [Read here for more details](https://github.com/poanetwork/wiki/wiki/xDai-Validator-Non-AWS)
  * alternatively you can use our automated playbooks to create a node on AWS (requires creating an account on AWS). [Follow this guide](https://github.com/poanetwork/wiki/wiki/xDai-Validator-AWS)

## III. Ansible Playbook Configuration
1. clone repository with ansible playbooks and checkout branch corresponding to xDai:
```bash
git clone https://github.com/poanetwork/deployment-playbooks.git
cd deployment-playbooks
git checkout dai
```

2. prepare files with ssh keys (replace `id_rsa.pub` with your key name)
```bash
cat ~/.ssh/id_rsa.pub > files/admins.pub
cp files/admins.pub files/ssh_validator.pub
```

3. create file with configuration settings:
```bash
cat group_vars/all.yml.network group_vars/validator.yml.example > group_vars/all.yml
```

4. edit `group_vars/all.yml` file in your favourite text editor, e.g. `nano`:
```bash
nano group_vars/all
```

Provide the following configuration parameters:
  * `NODE_FULLNAME` - enter your/your organization name (this will be publicly visible)
  * `NODE_ADMIN_EMAIL` - enter your public email (this will be publicly visible)
  * `NETSTATS_SERVER` - ask one of existing validators (e.g. POA) to provide you with correct url of netstats server 
  * `NETSTATS_SECRET` - ask one of existing validators (e.g. POA) to share netstats secret code with you. **Don't share it with non-validators or people outside of xDai network**
  * `MINING_KEYFILE` - insert _content_ of your mining keystore file here, enclosed in single brackets. The result should look similar to this:
```yaml
MINING_KEYFILE: '{"address":"..."}'
```
  * `MINING_ADDRESS` - insert your mining key address, e.g.
```yaml
MINING_ADDRESS: "0x..."
```
  * `MINING_KEYPASS` - insert passphrase from keystore file

In `nano`, to save file and exit, use <kbd>CTRL+X</kbd> and then <kbd>Y</kbd>

## IV. Running ansible playbook
1. create file named `hosts` (again, using `nano` as an example)
```bash
nano hosts
```
with the following content (replace 192.0.2.1 with your node's actual ip address):
```ini
[validator]
192.0.2.1

[ubuntu]
192.0.2.1
```

2. run ansible playbook, replace path of `--key-file` argument with your desired SSH key
```bash
ansible-playbook -i hosts validator.yml -K --key-file "~/.ssh/id_rsa"
```
The process should complete successfully. During installation you may be asked to provide sudo password for the user _on remote host_.

3. open https://dai-netstat.poa.network and check that your node appears on the list and has >0 peers.

