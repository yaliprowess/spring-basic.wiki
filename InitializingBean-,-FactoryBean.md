**Bean PostProcessor** 
      InitializingBean - afterPropertiesSet()


 [Commit](https://github.com/yaliprowess/spring-basic/commit/d9b34d5e728034254da8a7a500ad0f0520ea7111)    
`git checkout d9b34d5e728034254da8a7a500ad0f0520ea7111`


`public void afterPropertiesSet() throws Exception {`
       `restTemplate = new RestTemplate(ignoreCertAndHostVerification());`
`}`


**FactoryBean**
      The object created by the FactoryBean are managed by Spring, but not instantiated or configured by Spring. By using a FactoryBean, you take responsibility for that yourself. All injection and config must be handled by the FactoryBean