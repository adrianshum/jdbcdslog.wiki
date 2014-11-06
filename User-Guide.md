# User Guide

## Original User Guide
Please refer to the original user guide at http://code.google.com/p/jdbcdslog/wiki/UserGuide for basic usage.  

You may also want to look into user guide of jdbcdslog-exp for reference.  However most features of jdbcdslog-exp should have been covered in this user guide.

## Vendor Interface Support
There should be no special configuration required.  With this feature, Proxies of Connection, Statement and ResultSet returned will not only implement the standard JDBC interfaces, but also "compatible" interfaces.  For example, if the Connection object returned is implementing Connection and OracleConnection, and if OracleConnection is extending Connection, the proxy will implement both interface.  In short, the following code should work:

    Connection conn = dataSource.getConnection();
    OracleConnection oraConn = (OracleConnection) conn;         // Not possible in old JDBC DS Log
    oraConn.oracleSpecificMethod();
    PreparedStatement stmt = oraConn.prepareStatement(....);    // will still be logged
    
JDK6+ has introduced `unwrap()` method to access underlying implementation.  It is also supported

    Connection conn = dataSource.getConnection();
    OracleConnection oraConn = conn.unwrap(OracleConnection.class); // Not possible in old JDBC DS Log
    oraConn.oracleSpecificMethod();
    PreparedStatement stmt = oraConn.prepareStatement(....);        // will still be logged

## Logging Before and After Statement

By default, we log after statement is executed.

With 

    jdbcdslog.logBeforeStatement=true


Log will look like

    2014-09-28 00:00:00,000 [INFO ] o.j.StatementLogger: START: java.sql.PreparedStatement.executeQuery: select * from foo where bar='bar1';
    2014-09-28 00:00:03,200 [INFO ] o.j.StatementLogger: END:   java.sql.PreparedStatement.executeQuery: select * from foo where bar='bar1';
    Elapsed Time: 3.14159 s.

As you can link up before and after log message, you can turn off the statement in after message.
    
    2014-09-28 00:00:00,000 [INFO ] Thread1 - o.j.StatementLogger: START: java.sql.PreparedStatement.executeQuery: select * from foo where bar='bar1';
    2014-09-28 00:00:03,200 [INFO ] Thread1 - o.j.StatementLogger: END: 
    Elapsed Time: 3.14159 s.

h2. Parameter display style

With

    jdbcdslog.inlineQueryParams=true    // default

Logs looks like the jdbcdslog-exp inline style

    2014-09-28 00:00:00,000 [INFO ] o.j.StatementLogger: END:   java.sql.PreparedStatement.execute: select * from foo where bar='bar1';
    Elapsed Time: 3.14159 s.


With

    jdbcdslog.inlineQueryParams=false

Logs looks like the jdbcdslog-exp inline style

    2014-09-28 00:00:00,000 [INFO ] o.j.StatementLogger: END: java.sql.PreparedStatement.execute: select * from foo where bar=? parameters: {1=bar1}
    Elapsed Time: 3.14159 s.
