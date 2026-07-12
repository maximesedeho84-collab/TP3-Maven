FROM tomcat:9

COPY tomcat-users.xml /usr/local/tomcat/conf/tomcat-users.xml

RUN cp -r /usr/local/tomcat/webapps.dist/* /usr/local/tomcat/webapps/

COPY context.xml /usr/local/tomcat/webapps/manager/META-INF/context.xml
