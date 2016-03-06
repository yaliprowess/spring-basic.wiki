# Different spring configurations for different environments

[Spring Profile commit](https://github.com/yaliprowess/spring-basic/commit/3e86add297985e79e31aa22a43e1ebd0b52657fd)

`git checkout 3e86add297985e79e31aa22a43e1ebd0b52657fd`

**Find the changes**

`<!-- Property file loader with spring profiles-->`
	`<beans>`
              `<!-- Default Dev env-->`
		`<bean id="placeholderConfig"`
			`class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">`
			`<property name="location" value="classpath:application-dev.properties" />`
		`</bean>`
	`</beans>`
		 
	`<beans profile="test">`
              `<!-- Test env-->`
		`<bean id="placeholderConfig"`
			`class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">`
			`<property name="location" value="classpath:application-test.properties" />`
		`</bean>`
	`</beans>`

**Run the application**: </br>

`mvn test` //The dev profile will be taken as default </br>

`mvn test -Dspring.profiles.active=test` // Choose the test environemnt </br>
