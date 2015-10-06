With the JiffyLogger CocoaPod, an example app is provided to demonstrate usage.

What JiffyLogger provides the ability to:

1. Create different types of loggers with each storing their individual logs to separate files.
2. Integrate a custom screen to view the logs for one particular logger. This screen incorporates the ability to trigger an export or a delete of that particular set of logs.

### Creating a Logger

You create a new Logger by subclassing the base logger, JiffyLogger and having your version implement the JFLogExportProtocol protocol.

    @interface YourExampleLogger : JFFileLogger<JFLogExportProtocol>
    + (JFCommunicationLogger *)shared; //singleton access method
    @end

Loggers make the most sense to be set up as singletons so they can be accessed from anywhere to add new logs. You'll want to set yours up this way as well.

    @implementation YourExampleLogger
    + (YourExampleLogger *)shared {
        static YourExampleLogger *logger = nil;
        if (!logger) {
            logger = [[JFCommunicationLogger alloc] initWithTimestamps:YES];
        }
        return logger;
    }
    ...
    @end
@end

You'll want to implement the methods that come along with the JFLogExportProtocol. These are as follows and are used for the exporting functionality that is included. If unimplemented the field will be left blank in the export email.

    - (NSString *)exportFilename;
    - (NSString *)subject;
    - (NSString *)logDestinationEmail;
    - (NSString *)messageBody;

### Viewing a Logger's logs
