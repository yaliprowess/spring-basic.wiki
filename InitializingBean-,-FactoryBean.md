**Bean PostProcessor** 
      InitializingBean - afterPropertiesSet()
     

`public void afterPropertiesSet() throws Exception {`
       `restTemplate = new RestTemplate(ignoreCertAndHostVerification());`
`}`


**FactoryBean**
      The object created by the FactoryBean are managed by Spring, but not instantiated or configured by Spring. By using a FactoryBean, you take responsibility for that yourself. All injection and config must be handled by the FactoryBean