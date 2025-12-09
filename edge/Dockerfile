# edge/Dockerfile - Java 8 + Hadoop 3.2.1 + Pig 0.17 + Spark 3.3.2 (Hadoop3)
FROM eclipse-temurin:8-jdk

# Versions - adjust if needed
ENV HADOOP_VERSION=3.2.1
ENV PIG_VERSION=0.17.0
ENV SPARK_VERSION=3.3.2
ENV SPARK_HADOOP_TAG=hadoop3

# Small toolchain
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      tar wget curl unzip rsync procps ssh jq ca-certificates gzip coreutils && \
    rm -rf /var/lib/apt/lists/*

# Create directories
RUN mkdir -p /opt /opt/hadoop /opt/pig /opt/spark /jobs /root/.ssh

# Copy tarballs into image (ensure build context includes edge/deps/)
COPY deps/hadoop-${HADOOP_VERSION}.tar.gz /opt/
COPY deps/pig-${PIG_VERSION}.tar.gz /opt/
COPY deps/spark-${SPARK_VERSION}-bin-${SPARK_HADOOP_TAG}.tgz /opt/

# Extract & arrange archives (robust)
RUN set -eux; \
    cd /opt; \
    # Hadoop
    tar -xzf hadoop-${HADOOP_VERSION}.tar.gz; \
    hd_dir=$(tar -tzf hadoop-${HADOOP_VERSION}.tar.gz | head -1 | cut -f1 -d"/"); \
    if [ -d "/opt/$hd_dir" ]; then mv "/opt/$hd_dir" /opt/hadoop; fi; \
    rm -f hadoop-${HADOOP_VERSION}.tar.gz; \
    # Pig
    tar -xzf pig-${PIG_VERSION}.tar.gz; \
    pig_dir=$(tar -tzf pig-${PIG_VERSION}.tar.gz | head -1 | cut -f1 -d"/"); \
    if [ -d "/opt/$pig_dir" ]; then mv "/opt/$pig_dir" /opt/pig; fi; \
    rm -f pig-${PIG_VERSION}.tar.gz; \
    # Spark: extract and symlink (don't mv into same-name)
    tar -xzf spark-${SPARK_VERSION}-bin-${SPARK_HADOOP_TAG}.tgz; \
    spark_dir=$(tar -tzf spark-${SPARK_VERSION}-bin-${SPARK_HADOOP_TAG}.tgz | head -1 | cut -f1 -d"/"); \
    # create or replace symlink /opt/spark -> extracted spark dir
    ln -sfn "/opt/${spark_dir}" /opt/spark; \
    rm -f spark-${SPARK_VERSION}-bin-${SPARK_HADOOP_TAG}.tgz


# Environment vars
ENV JAVA_HOME=/opt/java/openjdk
ENV HADOOP_HOME=/opt/hadoop
ENV PIG_HOME=/opt/pig
ENV SPARK_HOME=/opt/spark
ENV HADOOP_CONF_DIR=${HADOOP_HOME}/etc/hadoop
ENV PATH=${JAVA_HOME}/bin:${HADOOP_HOME}/bin:${HADOOP_HOME}/sbin:${PIG_HOME}/bin:${SPARK_HOME}/bin:${PATH}
ENV PYSPARK_PYTHON=python3

# Minimal Hadoop client configuration so edge can talk to the cluster's namenode.
ENV HADOOP_CONF_DIR=/opt/hadoop/etc/hadoop

RUN mkdir -p ${HADOOP_CONF_DIR} && \
    cat > ${HADOOP_CONF_DIR}/core-site.xml <<'EOF'
<?xml version="1.0"?>
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://namenode:8020</value>
  </property>
</configuration>
EOF


ENV HADOOP_CONF_DIR=/opt/hadoop/etc/hadoop

RUN cat > ${HADOOP_CONF_DIR}/hdfs-site.xml <<'EOF'
<?xml version="1.0"?>
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>
</configuration>
EOF


# Ensure ssh keys exist (some tools expect it)
RUN ssh-keygen -A || true

WORKDIR /jobs
CMD ["/bin/bash"]
