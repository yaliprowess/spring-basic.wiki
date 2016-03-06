Moving to annotation based bean configuration and dependency injection

[Commit](https://github.com/yaliprowess/spring-basic/commit/c89a8e429dd0845ee05f9374e68597dbfc0db90a)
`git checkout 3e86add297985e79e31aa22a43e1ebd0b52657fd`

**ReaderService.java**

`@Autowired`

`@Qualifier(value = "fileMessageReader")`

`public void setReader(MessageReaderService reader) {`

   `this.reader = reader;`
`}`

**application-context.xml**


`<context:annotation-config />`

xml namespace need to modify for spring context