Methods hooks are call back methods that spring can call our class during the lifecycle.

`<bean name="fileMessageReader" `
`class="com.yaliprowess.spring.session.basic.message.impl.FileMessageReaderImpl"`  		
`init-method="init">`

`public void init(){`
`  		builder = new StringBuilder();`
`}`