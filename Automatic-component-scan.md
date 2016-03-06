[Commit](https://github.com/yaliprowess/spring-basic/commit/3111829a79a58d292f65e039c0794fee1680221b)

`git checkout 3111829a79a58d292f65e039c0794fee1680221b`

When we configure the component scan , Spring will automatically import the beans into the container so you don’t have to define them explicitly with XML.

`@Service(value = "readerService")`

`@Component(value = "restClient")`

Remove the bean(readerService,restClient) registration from the configuration file

**application-context.xml**

`<context:component-scan base-package="com.yaliprowess.spring.session.basic"/>`


@Service – Annotate bean at service layer
@Controller – Annotate bean at presentation layer
@Repository – Annotate bean at persistence layer
@Component – Commonly used across application, Utility classes. 