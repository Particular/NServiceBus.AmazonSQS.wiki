If you're running a system using NServiceBus that is deployed on auto-scaled EC2 instances, using SQS gives you the least amount of friction in terms of development and operations.

## AWS Auto-Scaling Doesn't Play Nice With Local MSMQ

Consider the following idiomatic NServiceBus setup on AWS. An endpoint is deployed on an EC2 instance. The EC2 instance has an EBS volume attached. The endpoint uses local MSMQ's that are stored on the EBS volume. 

This approach gives you great sending performance (as Bus.Send only needs to write to the local drive) and great durability of your messages (as EBS is geo-redundant by default). This approach will work really well for a ["pet"](http://www.lauradhamilton.com/servers-pets-versus-cattle) EC2 instance.

However, this approach doesn't mesh well with [AWS Auto Scaling](http://aws.amazon.com/autoscaling/) (AS hereafter). When AS needs to scale down, it simply terminates EC2 instances with no warning. AS provides no mechanism to allow any on-instance queues to drain before the instance is terminated. If you're using the default AS setup, the EBS volume attached to the instance will be terminated as well - resulting in loss of messages.

You could configure AS to not terminate any EBS volumes when scaling down - however, this leaves you with an orphaned volume, potentially with messages on it, with nothing processing them. Naturally this is a problem if you have SLAs to meet.

There are certainly solutions to these problems. However, the guidance from Amazon is, very simply, "use SQS as your queue!" Using SQS as your transport will help you get the most out of AWS and the Auto Scaling feature in particular.

