
1. In order to use this framework, you need to add this repository to your POM:

		<repositories>
			<repository>
				<id>raw.github.com/SQiShER</id>
				<url>https://raw.github.com/SQiShER/mvn-repos/master/releases/</url>
				<snapshots>
					<enabled>false</enabled>
				</snapshots>
			</repository>
			…
		</repositories>


2. And then this dependency:

		<dependency>
			<groupId>de.danielbechler</groupId>
			<artifactId>java-object-diff</artifactId>
			<version>0.8.1</version>
		</dependency>

3. That's it! Now you're ready to go!