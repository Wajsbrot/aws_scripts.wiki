This page describe how to use the Amazon Web Services virtual servers (EC2) conveniently from the command line interface.

== Configure Command Line Interface (CLI) ==

=== Launch instance ===
Following the instructions of [http://docs.aws.amazon.com/cli/latest/userguide/installing.html#install-with-pip amazon's page]. 

<syntaxhighlight lang="bash">sudo pip install awscli </syntaxhighlight>Test the installation with 
<syntaxhighlight lang="bash">
aws test </syntaxhighlight>

Beware that aws command autocompletion is not available by default. One has to add <syntaxhighlight lang="bash">complete -C '/usr/local/bin/aws_completer' aws</syntaxhighlight> to the .bashrc file to enable autocompletion.

Then, follow the first step of [http://docs.aws.amazon.com/cli/latest/userguide/tutorial-ec2-ubuntu.html this page] to set up your credentials.

Request a spot instance ([http://docs.aws.amazon.com/cli/latest/reference/ec2/request-spot-instances.html here]).
Check the state of your request with 
<syntaxhighlight lang="bash">aws ec2 describe-spot-instance-requests</syntaxhighlight>
Once it displays the message : "Your Spot request is fulfilled." you can connect to it with the InstanceId.

Follow [http://docs.aws.amazon.com/cli/latest/userguide/tutorial-ec2-ubuntu.html this page]  from step 2.

=== Connect to an instance ===
Now that you have set up everything and retrieve the instance ip you can connect to it with a key pair, created with the following command. 
<syntaxhighlight lang="bash"> 
aws ec2 create-key-pair --key-name your_key_name --query 'KeyMaterial' --output text > your_key_name.pem
</syntaxhighlight>

Set the right access: <code> chmod 400 your_key_name.pem </code>

Connect with: <syntaxhighlight lang="bash"> ssh -i your_key_name.pem ubuntu@your_instance_ip </syntaxhighlight> 

==== The "Permission denied (publickey)." problem ====
If you get this message when connecting to your instance, it means you have to:
* check you have the right access to your key: <code> chmod 400 your_key_name.pem </code>

=== Terminate instance ===
To kill an instance after usage ([http://docs.aws.amazon.com/cli/latest/userguide/cli-ec2-launch.html from there]) <syntaxhighlight lang="bash">aws ec2 terminate-instances --instance-ids "your_instance_id"</syntaxhighlight>

Get your instance id with, for instance
<syntaxhighlight lang="bash">
aws ec2 describe-instances |grep InstanceId|sed 's/ *"InstanceId": "\(.*\)",/\1/'
</syntaxhighlight>

