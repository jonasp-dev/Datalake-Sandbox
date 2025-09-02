# Use Apache Hive image as base
ARG HIVE_VERSION=4.0.0
FROM apache/hive:${HIVE_VERSION}

# Set environment variables
ENV SERVICE_NAME=metastore \
    DB_DRIVER=postgres \
    SERVICE_OPTS="-Djavax.jdo.option.ConnectionDriverName=org.postgresql.Driver \
                  -Djavax.jdo.option.ConnectionURL=jdbc:postgresql://postgres:5432/metastore_db \
                  -Djavax.jdo.option.ConnectionUserName=hive \
                  -Djavax.jdo.option.ConnectionPassword=password"

# Create warehouse directory
VOLUME /opt/hive/data/warehouse

# Copy Postgres JDBC driver into Hive lib
# (assumes you place the JAR in the same directory as the Dockerfile)
COPY postgresql-42.7.7.jar /opt/hive/lib/postgres.jar

# Expose Hive Metastore Thrift port
EXPOSE 9083

# Run the Hive Metastore service
CMD ["/opt/hive/bin/hive", "--service", "metastore"]
