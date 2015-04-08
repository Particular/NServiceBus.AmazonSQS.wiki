Below is a list of significant technical decisions made in the development of this project. Nothing is set in stone, all of these are up for discussion.

## NServiceBus Headers Go In The SQS Message Body
At first blush it may seem obvious to put the message headers in the SQS "message attributes". However, each SQS message can only contain 10 attributes. It seems entirely likely that there are lots of systems out there that use more than 10 headers on certain messages, so this approach isn't suitable.

Instead, NServiceBus headers are placed inside the SQS message body, in a JSON serialized format.

## Keep AWS Credentials Out Of The Project
The AWS SDK for .NET provides a few different ways to provide credentials to AWS. Use of the EnvironmentAWSCredentials class should be avoided altogether whilst this project is hosted in a public repo. The EnvironmentAWSCredentials class requires that AWS keys be placed in the app.config file, which is checked in to the repo. Naturally there is a risk that the keys will be pushed to the public repo and therefore compromised.

The current implementation uses the EnvironmentVariablesAWSCredentials, which requires that AWS keys be placed in environment variables instead. See [this section of the Getting Started page](https://github.com/ahofman/NServiceBus.AmazonSQS/wiki/Getting-Started#set-up-an-aws-account) for details on how to set up the environment variables. 

## Large Messages Are Placed In S3

Amazon SQS has a relatively small limit on the size of a message that can be sent - 256kB. This size includes the message body and all other metadata.

If we just use SQS alone, you will not be able to send messages larger than 256kB. This is a showstopper if you are consuming messages from the [NServiceBus HTTP Gateway](http://docs.particular.net/nservicebus/introduction-to-the-gateway) that were sent from a site that uses a transport that supports larger messages (e.g., MSMQ). If you have a 4MB message arriving over the gateway, it will be unable to send it to the SQS gateway queue.

To get around this limit, NServiceBus.AmazonSQS will upload message bodies that are larger than 256kB to S3, and then send an SQS message that contains the path to the S3 object. The receiving end receives the SQS message, downloads the message body from S3 (using the path contained in the SQS message), processes the message, deletes the SQS message and then finally deletes the S3 message. This way the effective size limit of a message is very large, and you needn't worry about it. All that is required is to set the [S3BucketForLargeMessages](https://github.com/ahofman/NServiceBus.AmazonSQS/wiki/Configuration-Options#s3bucketforlargemessages) and [S3KeyPrefix](https://github.com/ahofman/NServiceBus.AmazonSQS/wiki/Configuration-Options#s3keyprefix) configuration options, and NServiceBus.AmazonSQS takes care of the rest.

Only messages that are larger than 256kB are sent via S3. Messages that can fit in a single SQS message only use SQS.

This technique is separate from the [databus](http://docs.particular.net/nservicebus/databus) implementation in NServiceBus, although it is a similar idea.

Hang on, we don't have transactions that span SQS and S3! What happens if the receiver deletes the SQS message, but fails to delete the S3 message body? Well, The transport will only delete the SQS message if the message was successfully processed, so there is no data loss - just an S3 object that is left dangling. To clean these old objects up, the transport will configure the S3 bucket to automatically delete any objects beyond a certain age, so you don't end up paying for the storage of orphaned message bodies.

## Use SQS Long Polling To Reduce Operational Costs

Amazon's billing model for SQS charges you per API call made to the SQS service. This means that the more you poll a queue, the more money you spend. Therefore, we would prefer to minimize the number of times we poll a queue.

SQS supports [Long Polling](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-long-polling.html) of queue messages. This allows us to make a single API call that will spin and wait for messages to appear in the queue. 

The NServiceBus.AmazonSQS transport hard-codes the long polling time out to 20 seconds (the maximum value recommended by Amazon). This means that when there are no messages in a queue, the transport will only poll the queue three times a minute. 

## Receive Many Messages Per API Call

As above, we want to minimize the number of times we poll a queue in order to minimize the amount of money we pay. 

The ReceiveMessage method allows us to receive multiple messages per call (up to 10 messages, or up to 256k in total size, whichever limit is hit first). Receiving as many messages as possible will minimize the amount of money you pay to Amazon.

However, the tradeoff here is performance - if 10 messages are received at once, those 10 messages will be processed *serially*. On the other hand, of you receive 1 message at a time, but on 10 different threads, you will process each of those 10 messages in parallel, but pay for 10 API calls. 

We allow you to make your own choice on the tradeoff of performance vs. cost via the configuration parameter "[MaxReceiveMessageBatchSize](https://github.com/ahofman/NServiceBus.AmazonSQS/wiki/Configuration-Options#maxreceivemessagebatchsize)". If reducing costs is more important that performance, you would set this value to something relatively high (up to 10). If performance was more important, you'd set to to a lower value (as low as 1).  

## Allow Option To Use SQS Message Delays for Timeouts

SQS allows message senders to specify a time delay when sending a message. When a delay period is specified, receivers will not be able to receive a message until the delay period has expired. This SQS feature is an excellent fit for the timeouts feature in NServiceBus.

Using SQS message delays instead of NServiceBus' built in TimeoutManager means that a timeout queue is never used. Therefore, there's no need for each endpoint to run a bunch of threads that continually poll the timeout queue. This results in fewer SQS API calls, which saves you money. 

The caveat is that message delays in SQS can be no longer than 15 minutes. If your system requires timeouts that are longer than that, you'll need to use the default TimeoutManager implementation instead. 

Use of SQS message delays is opt-in. This can be configured like so:

    configuration.UseTransport<SqsTransport>()
        .UseSqsDeferral();

