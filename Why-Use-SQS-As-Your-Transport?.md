If you're running a system using NServiceBus that is deployed on auto-scaled EC2 instances, using SQS gives you the least amount of friction in terms of development and operations.

## AWS Auto-Scaling Doesn't Play Nice With Local MSMQ

Consider the following idiomatic NServiceBus setup on AWS. An endpoint is deployed on an EC2 instance. The EC2 instance has an EBS volume attached. The endpoint uses local MSMQ's that are stored on the EBS volume. 

This approach gives you great sending performance (as Bus.Send only needs to write to the local drive) and great durability of your messages (as EBS is geo-redundant by default). This approach will work really well for a ["pet"](http://www.lauradhamilton.com/servers-pets-versus-cattle) EC2 instance.

However, this approach doesn't mesh well with [AWS Auto Scaling](http://aws.amazon.com/autoscaling/) (AS hereafter). When AS needs to scale down, it simply terminates EC2 instances with no warning. AS provides no mechanism to allow any on-instance queues to drain before the instance is terminated. If you're using the default AS setup, the EBS volume attached to the instance will be terminated as well - resulting in loss of messages.

You could configure AS to not terminate any EBS volumes when scaling down - however, this leaves you with an orphaned volume, potentially with messages on it, with nothing processing them. Naturally this is a problem if you have SLAs to meet.

You could certainly invest some time and effort into coming up with solutions to these problems. However, the guidance from Amazon is, very simply, "use SQS as your queue!" Using SQS as your transport will help you get the most out of AWS and the Auto Scaling feature in particular.

## Hang On, Why Should I Care About Auto Scaling?

Because it minimizes your infrastructure costs and gives your system self-healing capabilities.

Auto-scaling exists so you can scale up and down based on demand. When the demands on your system are high, e.g., there are many incoming web requests or many messages in a queue, auto scaling should automatically add more workers to keep up, and when that demand subsides, auto scaling should automatically terminate workers so that you aren't paying for unused infrastructure. If configured well, Auto Scaling will give you just enough processing power to cope with the load on your system at any given time, for the lowest possible cost.

Auto-scaling isn't just about scaling however. Perhaps even more importantly, it gives your system the ability to recover from faults automatically - to heal itself.

Auto-scaling periodically performs a customisable health check on each server in the group. If a server is "unhealthy", it is simply terminated. A brand new instance is then created to replace it. This mechanism gives your system the capability to automatically recover from pretty much any kind of fault that occurs in your servers.

To put it simply, if you're on AWS, and you're not using Auto Scaling, you might be paying too much for EC2, and your system may not be as resilient as it could be.

## What About RabbitMQ?

If you're expecting high volumes of messages (i.e., millions per day), and your SLA's are tight (I.e., delays of a few minutes are not acceptable) then RabbitMQ will be a better fit for you.

Otherwise, SQS will perform just fine, cost roughly the same, and will be much, much easier to set up, operate and monitor.

More on this soon...
