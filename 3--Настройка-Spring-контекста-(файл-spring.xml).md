## Spring контекст

Spring - это очень популярный фреймворк, позволяющий упростить создание java-приложений. Основная концепция данного фреймворка - создание контекста приложения, то есть некой виртуальной области памяти, в которой будет храниться все то, что нужно для работы нашему приложению. В основном в контексте хранятся бины <bean>, которые являются java-объектами некоторых классов. Основное отличие бина от обычного экземпляра класса - это то, что бин создается при запуске приложения, существует в контексте (контейнере), и ждет пока его оттуда достанут и как-то используют. Как только бин перестает использоваться он не удаляется, он снова возвращается в контекст-контейнер. Это позволяет экономить очень много памяти и не писать бесконечные new для создания нужных объектов. Эти объекты уже созданы и ждут пока их достанут из контекста. 

### Структура файла с описанием контекста

Вверху идет шапка контекста с описанием настроек xml-тегов. Сильно разбираться в ней смысла нет. Шапка стандартная почти для всех spring-java приложений.
``` 
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"
       xmlns:tx="http://www.springframework.org/schema/tx" xmlns:bean="http://www.springframework.org/schema/cache"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation=
               "http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
               http://www.springframework.org/schema/context
         http://www.springframework.org/schema/context/spring-context-3.0.xsd
		http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-4.0.xsd
		http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-4.0.xsd
		http://www.springframework.org/schema/cache http://www.springframework.org/schema/cache/spring-cache.xsd">

</beans>
```

После шапки внутри тегов <beans></beans> идет описание настроек контекста и бинов.

#### Пример настройки контекста (неявное объявление бинов):
```
    <context:component-scan base-package="dal"/>
```
Здесь указывается namespace из шапки `context` и в теге `component-scan base-package` указывается имя пакета, который нужно сканировать при поиске бинов. Таких пакетов может быть несколько.
```
    <context:component-scan base-package="dal"/>
    <context:component-scan base-package="dao"/>
    <context:component-scan base-package="service"/>
```

#### Пример явного объявления бинов:
```
	<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource"
		destroy-method="close">
		<property name="driverClassName" value="org.postgresql.Driver" />
		<property name="url" value="jdbc:postgresql://localhost:5432/postgres" />
		<property name="username" value="postgres" />
		<property name="password" value="123" />
	</bean>
```
Здесь объявляется бин с именем `dataSource` (имена бинов начинаются с маленькой буквы), указывается какому классу принадлежит этот бин - `BasicDataSource` (всегда указывается полное имя класса). Далее между тегами `<bean></bean>` прописывают чему равны свойства бина. 
```
         <property name="driverClassName" value="org.postgresql.Driver" />
```
Свойства бина - это те же самые приватные переменные класса. В приведенном примере у нас есть класс `BasicDataSource`, в котором есть поле класса `private String driverClassName;` и мы ему задаем строковое значение `org.postgresql.Driver`. Если открыть исходный код библиотечного класса `BasicDataSource`, то можно увидеть какими еще полями он обладает.

#### Преимущество при использовании бина `dataSource`
Использование бина `dataSource` позволяет сократить количество кода. Нам не нужно каждый раз прописывать, что мы открываем соединение с базой данных с помощью такого-то драйвера, а стучимся мы туда-то и с таким-то паролем. Мы просто достанем бин `dataSource` и у нас уже автоматически все будет подключено без явного запроса на создание и закрытие соединения (`Connection c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/postgres", "postgres", "123");`). Это все будет делать за нас `Spring`. Он же будет отлавливать и обрабатывать все ошибки (при разрыве связи например).


#### Бин `hibernate4AnnotatedSessionFactory`
Для работы с базой данных мы используем специальную библиотеку `hibernate`, которая позволит упростить многие из нужных нам операций взаимодействия. Для того, чтобы использовать эту библиотеку, создаем бин `hibernate4AnnotatedSessionFactory`
```
<bean id="hibernate4AnnotatedSessionFactory"  class="org.springframework.orm.hibernate4.LocalSessionFactoryBean">
    <property name="dataSource" ref="dataSource" />
    <property name="annotatedClasses">
        <list>
            <value>dao.User</value>
            <value>dao.Post</value>
        </list>
    </property>
    <property name="hibernateProperties">
        <props>
            <prop key="hibernate.dialect">org.hibernate.dialect.PostgreSQL9Dialect</prop>
            <prop key="hibernate.current_session_context_class">thread</prop>
	    <prop key="hibernate.show_sql">true</prop>
	    <prop key="hibernate.hbm2ddl.auto">update</prop>
        </props>
    </property>
</bean>
```

При заполнении свойств бина указываем `dataSource`  `<property name="dataSource" ref="dataSource" />`. Здесь указывается не значение свойства а ссылка (`ref` от слова `reference`) на другой бин. dataSource это не строка и не число, это целый объект, поэтому для присвоения значения используем не `value=`, а `ref=`.
Далее списком указываются аннотированные классы (свойство `annotatedClasses`), то есть классы, которые мы планируем сохранять в базу данных.
   ```
 <property name="annotatedClasses">
        <list>
            <value>dao.User</value>
            <value>dao.Post</value>
        </list>
    </property>
```
Далее - настраиваем свойства библиотеки `hibernateProperties`. Указываем диалект `SQL` на который библиотека будет переводить java код (для нас нужна совместимость с БД `PostgreSQL`), указываем свойства сессии, указываем хотим ли мы видеть в консоли `sql` который генерит библиотека и указываем режим взаимодействия в БД. При заполнении каждого из этих свойств в IDEA будут всплывать подсказки возможных значений.
```
    <property name="hibernateProperties">
        <props>
            <prop key="hibernate.dialect">org.hibernate.dialect.PostgreSQL9Dialect</prop>
            <prop key="hibernate.current_session_context_class">thread</prop>
	    <prop key="hibernate.show_sql">true</prop>
	    <prop key="hibernate.hbm2ddl.auto">update</prop>
        </props>
    </property>
```

### Кастомные настройки
Для нашего проекта в файле конфигурации `spring.xml` нужно указать:
1. Пакеты, в которых будут лежать наши бины (все, что будет с аннотациями `@Service`, `@Repository`, `@Entity`)
```
    <context:component-scan base-package="dal"/>
```
2. Настройки подключения к БД 
```
	<property name="driverClassName" value="org.postgresql.Driver" />
	<property name="url" value="jdbc:postgresql://localhost:5432/postgres" />
	<property name="username" value="postgres" />
	<property name="password" value="123" />
```
3. Аннотированные классы для `hibernate` (что будем сохранять в БД)
```
 <property name="annotatedClasses">
        <list>
            <value>dao.User</value>
            <value>dao.Post</value>
        </list>
    </property>
```