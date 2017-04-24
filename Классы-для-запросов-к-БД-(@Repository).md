Для работы с БД принято использовать DAO-классы с аннотацией `@Repository`. Эти классы создают в пакете `dal` (data access logic), они отвечают за сохранение, удаление и поиск информации в БД.
Для каждой сущности `@Entity` создается свой DAO-класс. Например для сущности `User` имеем DAO-класс `UserDaoImpl.java`.
Кроме DAO-класса по спецификации Spring-а необходимо создать DAO-интерфейс для доступа к этому классу `UserDao.java`. Интерфейс будет содержать список реализуемых методов, а класс - реализацию (описание) этих методов. 
```java
public interface UserDao {

}
```
```java
@Repository
public class UserDaoImpl implements UserDao {

}
```

Рассмотрим два подхода к реализации запросов к БД:
* через бин `private SessionFactory sessionFactory;`
* через бин `private DataSource dataSource;`
    

### Запросы к БД через SessionFactory

Для реализации запросов через SessionFactory подключаем соответствующий бин аннотацией `@Autowired`
```java
    @Autowired
    private SessionFactory sessionFactory;
```
Здесь наиболее простой из запросов к БД - это запрос на сохранение новой записи в таблицу. Для того, чтобы операция выполнилась успешно, нам необходимо с помощью фабрики сессий открыть сессию работы в БД (`Session session = this.sessionFactory.openSession();`) и открыть транзакцию внутри этой сесии (`Transaction tx = session.beginTransaction();`). Это стандартные процедуры, которые нужно выполнить перед тем как наша сессия будет что-то сохранять (`session.persist(entity);`). После окончания выполнения запросов к БД транзакцию следует подтвердить (закоммитить) (`tx.commit();`), а сессию - закрыть (`session.close();`).
```java
    public void save(User entity) {
        Session session = this.sessionFactory.openSession();
        Transaction tx = session.beginTransaction();

        session.persist(entity);

        tx.commit();
        session.close();
    }
```
Подобный способ взаимодействия удобен в случае простых запросов создания, апдейта или удаления сущностей.


### Запросы к БД через DataSource
Для реализации запросов через `DataSource` подключаем соответствующий бин аннотацией `@Autowired`
```java
    @Autowired
    private DataSource dataSource;
```
Такой бин используется при составлении запросов на чистом SQL. При этом для их исполнения используется класс `JdbcTemplate` (java data base connection template), который автоматически через `dataSource` осуществляет подключение к БД и открытие транзакций.

Для примера рассмотрим метод поиска информации о пользователе по его имени и фамилии.
```java
    public User findByFirstNameAndLastName(String firstName, String lastName) {
        JdbcTemplate jdbc = new JdbcTemplate(dataSource);

        String sql = ""
                + " SELECT * FROM JAVA_TASK.USER "
                + " WHERE FIRST_NAME = ? "
                + " AND LAST_NAME = ? ";

        User user = (User) jdbc.queryForObject(
                sql,
                new Object[] { firstName, lastName },
                new UserRowMapper(User.class)
        );

        return user;
    }
```
Первым шагом происходит создание экземпляра класса `JdbcTemplate`, который будет исполнять наши запросы.
```java
JdbcTemplate jdbc = new JdbcTemplate(dataSource);
```
Далее формируем строку SQL запроса, в которой вопросительными знаками отметим места вставки параметорв запроса (имени и фамилии).
```java
        String sql = ""
                + " SELECT * FROM JAVA_TASK.USER "
                + " WHERE FIRST_NAME = ? "
                + " AND LAST_NAME = ? ";
```
Третьим этапом отдаем строку с SQL запросом на исполнение. При этом в параметрах функции `queryForObject()` указываем SQL-строку (`sql`), параметры, подставляемые вместо вопросительных знаков (`new Object[] { firstName, lastName }`) и экземпляр класса UserRowMapper, который поможет нам распарсить полученный от БД ответ в нужную нам сущность `User` (`new UserRowMapper(User.class)`). 
```java
        User user = (User) jdbc.queryForObject(
                sql,
                new Object[] { firstName, lastName },
                new UserRowMapper(User.class)
        );
```
