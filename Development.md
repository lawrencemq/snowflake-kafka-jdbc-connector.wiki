Compiling:

`GPG_TTY=$(tty) JAVA_HOME="$(/usr/libexec/java_home -v 11)" mvn clean package`

Signing:

```
cd target/components packages                                                                                                                                                                                      
gpg --detach-sign --armor lawrencemq-snowflake-kafka-jdbc-connector-<version>.zip 
```