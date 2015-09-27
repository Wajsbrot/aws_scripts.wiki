This page describe how to use the Amazon Web Services virtual servers (EC2) conveniently from the command line interface.

## Configure Command Line Interface (CLI)

### Launch instance
Following the instructions of [amazon's page](http://docs.aws.amazon.com/cli/latest/userguide/installing.html#install-with-pip). 
Install the package 
```bash 
sudo pip install awscli
```

Test the installation with `` aws test``

Beware that aws command autocompletion is not available by default. One has to add 
```bash 
complete -C '/usr/local/bin/aws_completer' aws
``` 
to the .bashrc file to enable autocompletion.

Then, follow the first step of [http://docs.aws.amazon.com/cli/latest/userguide/tutorial-ec2-ubuntu.html this page] to set up your credentials.

Request a spot instance ([http://docs.aws.amazon.com/cli/latest/reference/ec2/request-spot-instances.html here]).
Check the state of your request with 
<syntaxhighlight lang="bash">aws ec2 describe-spot-instance-requests</syntaxhighlight>
Once it displays the message : "Your Spot request is fulfilled." you can connect to it with the InstanceId.

Follow [this page](http://docs.aws.amazon.com/cli/latest/userguide/tutorial-ec2-ubuntu.html this page)from step 2.

### Connect to an instance 
Now that you have set up everything and retrieve the instance ip you can connect to it with a key pair, created with the following command. 
```bash
aws ec2 create-key-pair --key-name your_key_name --query 'KeyMaterial' --output text > your_key_name.pem
```

Set the right access: `` chmod 400 your_key_name.pem ``

Connect with:
```bash 
ssh -i your_key_name.pem ubuntu@your_instance_ip
```

#### The "Permission denied (publickey)." problem
If you get this message when connecting to your instance, it means you have to:
* check you have the right access to your key: `` chmod 400 your_key_name.pem ``

### Terminate instance 
To kill an instance after usage ([http://docs.aws.amazon.com/cli/latest/userguide/cli-ec2-launch.html from there]) 
```bash 
aws ec2 terminate-instances --instance-ids "your_instance_id"
```

Get your instance id with, for instance
```bash
aws ec2 describe-instances |grep InstanceId|sed 's/ *"InstanceId": "\(.*\)",/\1/'
```
