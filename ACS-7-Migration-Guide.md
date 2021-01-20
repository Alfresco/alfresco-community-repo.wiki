# ACS 7 Migration Guide

### Synopsis
This page describes guidelines to migrate the code written on top of ACS to support the latest libraries included in 7.0 release.

Content:
* [Spring](#spring)
* [Camel](#camel)

### Spring:
 
Spring has been upgraded to 5.3.2
* `MockHttpServletResponse` -  contentType property is now updated via `MockHttpServletResponse::setCharacterEncoding()`. Any tests using `MockHttpServletResponse` need to update existing assertions on contentType, e.g:
````
 - assertThat(response.getContentType()).isEqualTo("test/plain");
 + assertThat(response.getContentType()).isEqualTo("test/plain;charset=UTF-8");
````

* Spring’s `SQLExceptionTranslator` implementations do not throw a fallback `UncategorizedSQLException` anymore but rather leave this up to the caller. However, it may still be thrown by custom translators, therefore it is a good idea to verify that before updating any code. 

* New method has been introduced in `org.springframework.transaction.interceptor.TransactionAttribute`. Classes implementing it will also need to implement:
```` 
Collection<String> getLabels();
````

### Camel:

Camel has been upgraded to 3.7.0
* _camel-core_ has been split into multiple jars. With Maven, you can either use only the dependencies on the modules you need, or directly _camel-core_, as it has transitive dependencies on all of its modules, except for _camel-main_.

* many of the core components have been moved out of _camel-core_ to individual components. Thus, for each endpoint prefix we need to add its corresponding maven dependency, e.g. "direct:alfresco.default" endpoint needs _camel-direct_.

* Default value of `useBreadcrumb` in camel context has changed to `false` with camel 3. Configuration example below:
````
<camelContext id="alfrescoCamelContext" xmlns="http://camel.apache.org/schema/spring" useBreadcrumb="true">
   <contextScan/>
   <camel:jmxAgent id="agent" mbeanObjectDomainName="Alfresco.Camel" />
   <template id="camelProducerTemplate" defaultEndpoint="direct:alfresco.default" />
</camelContext>
````

* _JMS Connection Factory_ needs to be defined in the messaging context:
````
<bean id="jms" class="org.apache.camel.component.jms.JmsComponent">
   <property name="connectionFactory" ref="pooledConnectionFactory" />
   <property name="transacted" value="${messaging.transacted}" />
   <property name="transactionManager" ref="messagingTransactionManager" />
</bean>
````



