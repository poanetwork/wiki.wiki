# How to configure and setup AWS autoscaling
There is Load Balancer and Auto Scaling Group for every chain. Load Balancer contains target group(TG) with main instance. Then response to TG more then 1sec at 3 control points(3min), new instance will be created and added to auto scaling target group. It takes up to 10min.  Then response to TG less then 1sec at 3 control points(3min), new instance will be terminated from auto scaling TG. Every day new snapshot is created from main instance volume, new ami is created from new snapshot, then launch template is updated with new ami by lambda functions.  
If you want to create such configuration, you should create role for lambda functions with necessary access. Example for `us-east-1` region: 
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ec2:Describe*",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "ec2:Region": "us-east-1"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DeleteSnapshot",
                "ec2:ModifySnapshotAttribute",
                "ec2:CreateTags",
                "ec2:CreateSnapshot",
                "ec2:CreateLaunchTemplateVersion",
                "ec2:ResetImageAttribute",
                "ec2:DeregisterImage",
                "ec2:GetLaunchTemplateData",
                "ec2:RegisterImage",
                "ec2:ResetSnapshotAttribute",
                "ec2:DescribeLaunchTemplateVersions",
                "ec2:CreateImage"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "ec2:Region": "us-east-1"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": "logs:*",
            "Resource": "arn:aws:logs:*:*:*"
        }
    ]
}
```
Then you have to do:  
* From basic instance you create snapshot, then create ami from it. 
* Go to AutoScaling groups > create auto scaling group > Select Launch Template.
* * AMI ID: ami-12345678
* * Instance type: r5.large
* * Key pair name: mykey
* * Network type: VPC
* * Security Groups: group_with_open_necessary_ports
* * Add tag `name = ..._as_rpc` to give names to instances
* * Advanced details:
* * * EBS-optimized instance: Enable
* * * User data:  
```bash
#!/bin/bash  
inst_id=$(curl -s http://169.254.169.254/latest/meta-data/instance-id |  cut -c-8)  
ext_ip=$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)  
sed -i 's/nat="extip:.*/nat="extip:'$ext_ip'"/g' /home/bootnode/node.toml  
sed -i 's/"INSTANCE_NAME"    : "Bootnode-ASG-.*/"INSTANCE_NAME"    : "Bootnode-ASG-'$inst_id'",/g' /home/bootnode/eth-net-intelligence-api/app.json  
rm -fr /home/bootnode/logs/* /home/bootnode/parity_data/network/key  
sleep 5  
systemctl restart poa-netstats.service  
systemctl restart poa-parity.service  
systemctl restart nginx.service  
```
* Create Load Balancer with TG
* Create alarm (Monitoring tab in TG) from metrics "Target Response Time". In newly created alarm configure AutoScaling to increase and decrease number of instances properly.
* Now create Auto Scaling Group using the Launch template created previously, with following additional configuration options:
* * Launch Template Version:Latest  
* * Target Groups:TG  
* * Termination Policies:NewestInstance  
* * Create a scaling policy  
* * * Simple scaling add number of instances using alarm  
* * * Simple scaling remove number of instances using alarm  
* Create lambda functions  
* * Create snapshot from basic volume (substitute `region` and `VolumeId`), Set script execution timeout to 15 seconds.:
```python
################################################
#creation new snapshot with tag auto_scaling:id#
################################################
import boto3
region = 'us-east-1'
###########
###tag key#
id_key = 'auto_scaling'
ec = boto3.client('ec2',region)
def lambda_handler(event, context):
#################################################################
###creation snapshot from root volume with tag auto_scaling:sokol        
    ec.create_snapshot(
        VolumeId = 'vol-13245679',
        TagSpecifications=[
            {   
                'ResourceType': 'snapshot',
                'Tags': [
                    { 
                        'Key': id_key,
                        'Value': 'sokol'
                    },
                ]
            },
        ],
    #DryRun=True
    )
    print("snapshot for sokol was created")
```
* * Create new ami, delete old ami, old snapshot, update template for chain sokol (substitute `region`, `id_value`, `LaunchTemp_Id`, `templ_version`, `Vol_Size` (in GB)). Set script execution timeout to 15 seconds.
This function should be run at least 1 hour after the first one.
```python
####################################
### creation ami                   #
### update launch template         #
### deletion previous ami,snapshots#
####################################
import boto3
import datetime
import time
##########
###tag key
id_key = 'auto_scaling'
id_value = 'sokol'
region = 'us-east-1'
Vol_Size = 128
LaunchTemp_Id = 'lt-123456789'
templ_version = '1'
ec = boto3.client('ec2',region)
def lambda_handler(event, context):
    now = datetime.datetime.today().strftime('%Y-%m-%d')
##########################
###list existing snapshots
    snapshots_new = ec.describe_snapshots(
        Filters=[
            {   'Name': 'status',
                'Values': 'completed',
                
                'Name': 'tag:auto_scaling',
                'Values':[
                       id_value
                    ]
            },
        ],
    #DryRun=True
    )
    for snap2 in snapshots_new['Snapshots']:
        image_name = datetime.datetime.today().strftime('%Y-%m-%d %H-%M')
        snap2_d = (snap2['StartTime'].strftime('%Y-%m-%d'))
        snap2_date = snap2_d[:10]
        if snap2_date == now:
            new_ami = ec.register_image(
                Architecture = 'x86_64',
                BlockDeviceMappings=[
                        {
                        'DeviceName': '/dev/sda1',
                        'Ebs': {
                        'DeleteOnTermination': True,
                        'SnapshotId': snap2['SnapshotId'],
                        'VolumeSize': Vol_Size,
                        'VolumeType': 'gp2'
                                },
                        },
                ],
                Description = 'ami auto_scaling',
                Name = image_name,
                EnaSupport = True,
                RootDeviceName = '/dev/sda1',
                VirtualizationType = 'hvm',
                #DryRun = True
            )
            print("new ami with name ",image_name,"was created")
        else:
            print("new ami wasn't created from old snapshot")
            
#########################
###changing tags at image
    ami_describe = ec.describe_images(
        Filters=[
                    {
                  'Name':'name',
                  'Values':[image_name]
                    },
                ],
#        DryRun=True
    )
    for ami in ami_describe['Images']:
        amitag = ec.create_tags(
            Resources=[
                ami['ImageId']
                ],
            Tags=[
                {
                'Key': id_key,
                'Value': id_value
                }
                ],
#            DryRun= True
        )
        print(ami['ImageId'],"was updated")
##################################################################
###listing and deletion old ami images with tag auto_scaling:sokol
    ami_describe_del = ec.describe_images(
        Filters=[
            {   'Name': 'status',
                'Values': 'available',
                
                'Name': 'tag:auto_scaling',
                'Values':[
                       id_value
                    ]
            },
        ],
#    DryRun = True
    )
    for ami_del in ami_describe_del['Images']:
        ami_d_del=(ami_del['CreationDate'])
        ami_date_del= ami_d_del[:10]
        if ami_date_del != now:
            print("deletion %s" % ami_del['ImageId'])
            ec.deregister_image(ImageId=ami_del['ImageId'])
        else:
            print(ami_del['ImageId'], "is last actual")
    time.sleep(3)
########################################################################
###list and deletion old completed snapshots with tag auto_scaling:sokol
    snapshots_exist = ec.describe_snapshots(
        Filters=[
            {   'Name': 'status',
                'Values': 'completed',
                
                'Name': 'tag:auto_scaling',
                'Values':[
                       id_value
                    ]
            },
        ],
    #DryRun=True
    )
    for snap_del in snapshots_exist['Snapshots']:
        snap_d_del = (snap_del['StartTime'].strftime('%Y-%m-%d'))
        snap_del_date = snap_d_del[:10]
        if snap_del_date != now:
            ec.delete_snapshot(SnapshotId = snap_del['SnapshotId'])
            print("deletion snapshot %s" % snap_del['SnapshotId'])
        else:
            print("snapshot ",snap_del['SnapshotId'], "is last actual")
#################################
###update template with new image
    for ami_up in ami_describe_del['Images']:
        ami_d_up = (ami_up['CreationDate'])
        ami_date_up = ami_d_up[:10]
        if ami_date_up == now:
            templ = ec.create_launch_template_version(
        #       DryRun = True,
                LaunchTemplateId = LaunchTemp_Id,
                SourceVersion = templ_version,
                LaunchTemplateData = {
                'ImageId': ami_up['ImageId']
                },
            )
            print("launch template",LaunchTemp_Id,"was updated")
```
* Create rules in CloudWatch with scheduler to run lambda functions
* Change dns record to CNAME Load Balancer