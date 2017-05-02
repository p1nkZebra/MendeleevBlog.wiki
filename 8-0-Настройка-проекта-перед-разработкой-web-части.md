Для того, чтобы проект определялся как web-проект выполним следующие действия.

### Шаг 1.
Настройка pom.xml
В файле pom.xml добавляем инструкции сборки проекта (`<packaging>war</packaging>`) в начало файла.
```xml
    <groupId>javaSpring2017</groupId>
    <artifactId>MendeleevBlog</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>
```
И добавляем зависимости в раздел `<dependencies>`
```xml
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>4.3.7.RELEASE</version>
        </dependency>

        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
            <version>4.3.7.RELEASE</version>
        </dependency>

        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>servlet-api</artifactId>
            <version>2.5</version>
        </dependency>

        <dependency>
            <groupId>jstl</groupId>
            <artifactId>jstl</artifactId>
            <version>1.2</version>
        </dependency>
```

### Шаг 2.
Создание и настройка папки `webapp`.
* В папке `main` создаем подпапку `webapp`. Эта папка будет хранить папки и файлы связанные с web-частью нашего приложения.
* В папке `webapp` создаем подпапку `WEB-INF`. Папка `WEB-INF` будет хранить описание web-контекста и файлы описания web-форм.

### Шаг 3.
Создание web-контекста.
Для описания web-контекста (настроек) приложения в папке `WEB-INF` создаем файл `web.xml`.
Для файла `web.xml` указывается:
* название приложения `<display-name>Mendeleev Blog</display-name>`
* имя сервлета `<servlet-name>MendeleevBlog</servlet-name>`
* маппинг для сервлета
```xml 
    <servlet-mapping>
        <servlet-name>MendeleevBlog</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>
```
* в конце указываем, где будет лежать spring-конфигурация
```xml
    <context-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>/WEB-INF/spring/springApplicationContext.xml</param-value>
    </context-param> 
```

```xml
<web-app id = "WebApp_ID" version = "2.4"
         xmlns = "http://java.sun.com/xml/ns/j2ee"
         xmlns:xsi = "http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation = "http://java.sun.com/xml/ns/j2ee
   http://java.sun.com/xml/ns/j2ee/web-app_2_4.xsd">

    <display-name>Mendeleev Blog</display-name>

    <servlet>
        <servlet-name>MendeleevBlog</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>

    <servlet-mapping>
        <servlet-name>MendeleevBlog</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>

    <context-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>/WEB-INF/spring/springApplicationContext.xml</param-value>
    </context-param>

    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>

</web-app>
```

### Шаг 4.
Создание контекста для сервлета (`MendeleevBlog-servlet.xml`).
В настройках сервлета указываем путь к файлам с описанием web-форм 
```xml
<property name = "prefix" value = "/WEB-INF/jsp/" />  
<property name = "suffix" value = ".jsp" />
```
и папку в проекте, в которой расположены классы-контролеры для перехвата сообщений от клиента к серверу
```xml
<context:component-scan base-package = "controller" />
```

Полный листинг файла `MendeleevBlog-servlet.xml`
```xml
<beans xmlns = "http://www.springframework.org/schema/beans"
       xmlns:context = "http://www.springframework.org/schema/context"
       xmlns:xsi = "http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation = "http://www.springframework.org/schema/beans
   http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
   http://www.springframework.org/schema/context
   http://www.springframework.org/schema/context/spring-context-3.0.xsd">

    <context:component-scan base-package = "controller" />

    <bean class = "org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name = "prefix" value = "/WEB-INF/jsp/" />
        <property name = "suffix" value = ".jsp" />
    </bean>

</beans>
```
### Шаг 5.
Копируем spring-контекст приложения по ранее указанному в настройках адрес.
```
<param-value>/WEB-INF/spring/springApplicationContext.xml</param-value>
```
Создаем папку `/WEB-INF/spring`, файл `springApplicationContext.xml` и копируем туда содержимое файла `spring4.xml` из папки resources.