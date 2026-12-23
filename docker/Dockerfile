FROM tomcat:10.1.57

LABEL org.opencontainers.image.vendor="emondrian"
LABEL org.opencontainers.image.authors="emondrian"
LABEL org.opencontainers.image.title="emondrian"
LABEL org.opencontainers.image.version="10.0.136"

# Clean default apps
RUN rm -rf /usr/local/tomcat/webapps/*

# 32 KB of request headers instead of Tomcat's 8 KB: behind an authentication gateway every request
# carries the user's groups (X-Forwarded-Groups) and access token (X-Forwarded-Access-Token). Set
# on the base image's own HTTP connector, so the rest of its server.xml stays as Tomcat ships it;
# the build fails if that connector is not found exactly once.
RUN f=/usr/local/tomcat/conf/server.xml \
 && test "$(grep -c '<Connector port="8080" protocol="HTTP/1.1"$' "$f")" = 1 \
 && sed -i 's#<Connector port="8080" protocol="HTTP/1.1"$#<Connector port="8080" protocol="HTTP/1.1" maxHttpHeaderSize="32768"#' "$f" \
 && test "$(grep -c 'maxHttpHeaderSize="32768"' "$f")" = 1

# Copy and unpack WAR at build time
COPY emondrian.war /tmp/emondrian.war
RUN mkdir /usr/local/tomcat/webapps/emondrian \
 && cd /usr/local/tomcat/webapps/emondrian \
 && jar -xf /tmp/emondrian.war \
 && rm /tmp/emondrian.war \
 && mkdir -p /usr/local/tomcat/heapdumps

# JVM defaults for every deployment (image 10.0.107). Without them the JVM took a quarter of the
# host's memory (1.9 GB on a 7.7 GB host), and when an OutOfMemoryError killed the segment-cache
# actor thread the server kept running but answered no query again, until a manual restart
# (BI01, 2026-12-11). Now it uses 70% of the container's memory limit (or of the host's, without
# a limit), exits on the first OutOfMemoryError so the compose file's `restart: unless-stopped`
# brings it back, and leaves one heap dump in /usr/local/tomcat/heapdumps (java_pid<N>.hprof, the
# size of the heap; the JVM does not overwrite an existing one, so delete it once read; copy it out
# with docker cp). Not in the logs directory any more (security audit 2026-12-19): a heap dump holds
# every environment value, token and password in memory, and the logs are readable through the
# server (MCP read_logs, /logs) by whoever holds logs.read.
# JDK_JAVA_OPTIONS is read by the java launcher and untouched by catalina.sh, so a deployment's
# JAVA_TOOL_OPTIONS, CATALINA_OPTS or JAVA_OPTS still apply on top: an explicit -Xmx there
# overrides the percentage; setting JDK_JAVA_OPTIONS itself replaces these defaults.
ENV JDK_JAVA_OPTIONS="-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/usr/local/tomcat/heapdumps"

EXPOSE 8080

# tomcat:10.1.57 is a JRE-slim image with neither curl nor wget, so the
# healthcheck uses bash's /dev/tcp instead of relying on either being present.
HEALTHCHECK CMD bash -c 'exec 3<>/dev/tcp/localhost/8080 && printf "GET /emondrian HTTP/1.0\r\n\r\n" >&3 && head -1 <&3 | grep -qE "HTTP/1\.[01] [0-9]{3}"'
