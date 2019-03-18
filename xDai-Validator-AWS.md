## Install aws cli and ansible modules on control machine
1. check if you have aws cli installed
```bash
aws --version
```
if not - install it following [these instructions](http://docs.aws.amazon.com/cli/latest/userguide/installing.html). The simplest way is to use `pip`:
```bash
pip install awscli --upgrade --user
```
Mac systems with homebrew installed:
```bash
brew install awscli
```

2. Also, use `pip` to install the following python packages required by ansible:
```bash
sudo pip install boto
sudo pip install boto3
```

## Configuring AWS account
1. Register (if you haven't already) and login to the AWS management console: https://aws.amazon.com/console/

2. to create credentials for cli, open IAM home https://console.aws.amazon.com/iam/home, select "Users" on the left hand side navigation bar and then click "Add user".  Pick a username, and check "Programmatic access" for "Access type".  NOTE: For clarity we recommend using identical usernames on your Ansible Control Station and your remote node.  For example, one can create a user named "ubuntu" on both your Ansible Control Station and your remote note.

3. Click "Next: Permissions" - you can choose any of the available options, and "Attach existing policies directly" is the simplest one. In the list of policy types, search for and then check "AmazonEC2FullAccess". Click "Next:Review".  Review your account and click "Create user" to proceed.

4. it is very important that you copy "Access Key ID" and "Secret Access Key" without leaving this page, because there is no other way to retrieve "Secret Access Key" later and you will have to start again and create another user. After copying this important information, select "Close".

5. after you've copied and saved your AWS secret keys, the next step is to upload your SSH public key. In the top left corner of the page select "Services -> EC2". On the left sidebar select "Network & Security" -> "Key Pairs". Click "Import Key Pair". Give a name to this keypair, otherwise base name of the file will be used (by default `id_rsa`). Browse your Ansible Control Station file system for the public key.

6. configure aws cli:
```bash
aws configure
```
provide your credentials (Access Key ID and Secret Access Key) from earlier. Choose a region for your account (e.g. `us-east-2`) and output format (`json` is recommended).

7. check that keypair was correctly imported:
```bash
aws ec2 describe-key-pairs
```
you should see your keypair name in the list.

8. choose available aws VPC and Subnet. Run this command to list subnets
```
aws ec2 describe-subnets
```
select any subnet with `"State": "available"` and non-zero `AvailableIpAddressCount`. You need to note `SubnetId` and `VpcId` of this subnet for later use.

9. clone repository with ansible playbooks and checkout branch corresponding to xDai:
```bash
git clone https://github.com/poanetwork/deployment-playbooks.git
cd deployment-playbooks
git checkout dai
```

10. go to `aws` folder
```bash
cd aws
```

11. create configuration file
```bash
cp group_vars/all.yml.example group_vars/all.yml
```

12. edit this file in your favourite text editor (e.g. `nano`)
```bash
nano group_vars/all.yml
```
and provide the following configuration parameters
```yaml
access_key: "your aws access key"
secret_key: "your aws secret key"

awskeypair_name: "aws keypair name"
region: "us-east-1" # you can choose a different region
vpc_id: "your VpcId"
vpc_subnet_id: "your SubnetId"
```
leave other parameters unchanged

13. run the playbook
```bash
ansible-playbook site.yml
```
the process should complete without errors

14. open aws console, go to ec2 instances and check that new instance is created, note it's IP address for later use in node configuration.
