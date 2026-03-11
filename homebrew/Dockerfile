FROM fullstackdatascience/jenkins:lts 

FROM fullstackdatascience/jenkins:lts

ARG JENKINS_VERSION=2.528.1
ARG JENKINS_URL=https://get.jenkins.io/war-stable/${JENKINS_VERSION}/jenkins.war

USER root

RUN apt-get update && \
    apt-get install -y curl wget git unzip openjdk-17-jdk && \
    rm -rf /var/lib/apt/lists/*

# use Java 17
ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
ENV PATH=$JAVA_HOME/bin:$PATH

# replace Jenkins core
RUN curl -L ${JENKINS_URL} -o /usr/share/jenkins/jenkins.war

USER jenkins