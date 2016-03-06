Methods hooks are call back methods that spring can call our class during the lifecycle.

[Commit](https://github.com/yaliprowess/spring-basic/commit/25cc0ef4efc925c204ad3e377bc120683d8e8d9f)
`git checkout 3e86add297985e79e31aa22a43e1ebd0b52657fd`


application-context.xml

`<bean name="fileMessageReader" `
`class="com.yaliprowess.spring.session.basic.message.impl.FileMessageReaderImpl"`  		
`init-method="init">`

FileMessageReaderImpl.java


`public void init(){`
`  		builder = new StringBuilder();`
`}`