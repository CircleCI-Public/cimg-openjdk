# vim:set ft=dockerfile:

# Do not edit individual Dockerfiles manually. Instead, please make changes to the Dockerfile.template, which will be used by the build script to generate Dockerfiles.

# By policy, the base image tag should be a quarterly tag unless there's a
# specific reason to use a different one. This means January, April, July, or
# October.

FROM cimg/base:2026.11-22.04

LABEL maintainer="CircleCI Execution Team <eng-execution@circleci.com>"

ENV JAVA_VERSION=17.0.21
ENV JAVA_HOME=/usr/local/jdk-${JAVA_VERSION}
# Interim mitigation for CVE-2026-114938 (Java4Shell): disable the x86-64 Base64
# intrinsic until patched Temurin builds ship for every line. JDK 8 lacks the flag and
# refuses to start with it (even with IgnoreUnrecognizedVMOptions), so it is gated per
# major version. JDK 8 and 11 are not affected. Remove once all lines are on fixed builds.
ARG JAVA4SHELL_MITIGATION_17=1
ARG JAVA4SHELL_MITIGATION_21=1
ARG JAVA4SHELL_MITIGATION_25=1
ARG JAVA4SHELL_MITIGATION_27=1
ENV JAVA_TOOL_OPTIONS=${JAVA4SHELL_MITIGATION_17:+-XX:-UseBASE64Intrinsics}

RUN [[ $(uname -m) == "x86_64" ]] && ARCH="x64" || ARCH="aarch64" && \
	JAVA_MAJOR_VERSION=$(echo "$JAVA_VERSION" | cut -d '.' -f 1) && \
	JAVA_PATCH_VERSION=$(echo "$JAVA_VERSION" | cut -d '.' -f 3) && \
	if [ "$JAVA_MAJOR_VERSION" = "8" ]; then \
		JAVA_BUILD=$(curl -s "https://api.github.com/repos/adoptium/temurin8-binaries/releases" | jq ".[] | select(.tag_name | startswith(\"jdk8u${JAVA_PATCH_VERSION}\")) | select(.tag_name | contains(\"-beta\") | not) | .tag_name" | tr -d '"'); \
		JAVA_BUILD="${JAVA_BUILD/jdk8u/}"; \
		JAVA_BUILD_SANITISED="${JAVA_BUILD//-/}"; \
		URL="https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u${JAVA_BUILD}/OpenJDK8U-jdk_${ARCH}_linux_hotspot_8u${JAVA_BUILD_SANITISED}.tar.gz"; \
	else \
		if [ "$JAVA_VERSION" = "$JAVA_MAJOR_VERSION".0 ]; then \
			START_WITH_VERSION=${JAVA_MAJOR_VERSION}; \
			JAVA_SEARCH=${JAVA_MAJOR_VERSION}; \
		else \
			START_WITH_VERSION=${JAVA_VERSION}; \
			JAVA_SEARCH=${JAVA_VERSION}; \
		fi && \
		JAVA_BUILD=$(curl -s "https://api.github.com/repos/adoptium/temurin${JAVA_MAJOR_VERSION}-binaries/releases" | jq "limit(1; .[] | select(.tag_name | startswith(\"jdk-${START_WITH_VERSION}+\"))) | .tag_name | split(\"+\")[1]" | tr -d '"'); \
		URL="https://github.com/adoptium/temurin${JAVA_MAJOR_VERSION}-binaries/releases/download/jdk-${JAVA_SEARCH}%2B${JAVA_BUILD%.*}/OpenJDK${JAVA_MAJOR_VERSION}U-jdk_${ARCH}_linux_hotspot_${JAVA_SEARCH}_${JAVA_BUILD%.*}.tar.gz"; \
	fi && \
	curl -sSL -o java.tar.gz "${URL}" && \
	sudo mkdir /usr/local/jdk-${JAVA_VERSION} && \
	sudo tar -xzf java.tar.gz --strip-components=1 -C /usr/local/jdk-${JAVA_VERSION} && \
	rm java.tar.gz && \
	if [[ "$JAVA_VERSION" == *"0.0"* ]]; then \
		sudo ln -s /usr/local/jdk-${JAVA_VERSION} /usr/local/jdk-17; \
	fi && \
	sudo ln -s /usr/local/jdk-${JAVA_VERSION}/bin/* /usr/bin/ && \
	sudo mkdir -p /etc/ssl/certs/java/cacerts && \
	sudo ln -s ${JAVA_HOME}/lib/security/cacerts /etc/ssl/certs/java/cacerts && \
	# Install packages to help with legacy image migration
	sudo apt-get update && sudo apt-get install -y fontconfig && \
	sudo rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* && \
	# The dual version command is to support OpenJDK 8
	java --version || java -version && \
	javac --version || javac -version

ENV MAVEN_VERSION=3.10.1 \
	PATH=/opt/apache-maven/bin:$PATH
RUN dl_URL="https://archive.apache.org/dist/maven/maven-3/${MAVEN_VERSION}/binaries/apache-maven-${MAVEN_VERSION}-bin.tar.gz" && \
	curl -sSL --fail --retry 3 $dl_URL -o apache-maven.tar.gz && \
	sudo tar -xzf apache-maven.tar.gz -C /opt/ && \
	rm apache-maven.tar.gz && \
	sudo ln -s /opt/apache-maven-* /opt/apache-maven && \
	mvn --version

# Gradle 9 requires JDK 17+, so JDK 8 and 11 stay on the latest Gradle 8.x.
ARG GRADLE_LATEST_VERSION=9.8.2
ARG GRADLE_8X_VERSION=8.14.6
ARG GRADLE_VERSION_8=${GRADLE_8X_VERSION}
ARG GRADLE_VERSION_11=${GRADLE_8X_VERSION}
ENV GRADLE_VERSION=${GRADLE_VERSION_17:-$GRADLE_LATEST_VERSION} \
	PATH=/opt/gradle/bin:$PATH
RUN dl_URL="https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip" && \
	curl -sSL --fail --retry 3 $dl_URL -o gradle.zip && \
	sudo unzip -d /opt gradle.zip && \
	rm gradle.zip && \
	sudo ln -s /opt/gradle-* /opt/gradle && \
	gradle --version

ENV SBT_VERSION=1.13.1 \
	PATH=/opt/sbt/bin:$PATH
# JDK 8 and 11 stay on mill 1.1.8.
ARG MILL_LATEST_VERSION=1.3.1
ARG MILL_VERSION_8=1.1.8
ARG MILL_VERSION_11=1.1.8
ENV MILL_VERSION=${MILL_VERSION_17:-$MILL_LATEST_VERSION}
RUN dl_URL="https://github.com/sbt/sbt/releases/download/v${SBT_VERSION}/sbt-${SBT_VERSION}.tgz" && \
	curl -sSL --fail --retry 3 $dl_URL -o sbt.tar.gz && \
	sudo tar -xzf sbt.tar.gz -C /opt/ && \
	sudo ln -s /opt/sbt-* /opt/sbt && \
	sbt about --allow-empty && \
	rm -rf sbt.tar.gz ~/project/project ~/project/target && \
	# install mill docs: http://mill-build.com/mill/Installation_IDE_Support.html#_mills_bootstrap_script_linuxos_x_only
	sudo curl -L https://repo1.maven.org/maven2/com/lihaoyi/mill-dist/${MILL_VERSION}/mill-dist-${MILL_VERSION}-mill.sh -o /usr/local/bin/mill && \
	sudo chmod +x /usr/local/bin/mill
