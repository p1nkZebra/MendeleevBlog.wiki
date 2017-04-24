Классы, аннотированные как `@Entity`, - называются классами-сущностями и соответствуют таблицам в БД.

Для приложения MendeleevBlog создаем классы-сущности для таблиц `User` и `Post` и помещаем в пакет `dao` (data access object).
Для таблицы User получаем класс `User` с полями `id`, `firstName`, `lastName`, `login`, `password`. Для связи таблицы `User` с таблицей `Post` используем поле `private Set<Post> posts = null;` оно будет соответствовать тому, что у одного пользователя есть много постов.
```java
@Entity
public class User {
    private Long id;
    private String firstName;
    private String lastName;
    private String login;
    private String password;
    private Set<Post> posts = null;
}
```

Далее добавляем пустой конструктор (генерируется автоматически через сочетание клавиш Alt+Insert)
```java
    public User() {

    }
```

и геттеры и сеттеры для всех полей класса User (генерируются автоматически через сочетание клавиш Alt+Insert)
```java
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getFirstName() {
        return firstName;
    }

    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    public String getLogin() {
        return login;
    }

    public void setLogin(String login) {
        this.login = login;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public Set<Post> getPosts() {
        return posts;
    }

    public void setPosts(Set<Post> posts) {
        this.posts = posts;
    }
```

Для описания соответствия между БД и java-классом добавляем аннотацию `@Table` именем класса и аннтотацию `@Column` над геттерами полей. 
* Для аннотации `@Table` указывается имя таблицы и имя схемы в БД `@Table(name = "USER", schema = "JAVA_TASK")`.
* Для аннотации `@Column` указывается имя колонки в БД `name`, обязательность заполнения `nullable` и уникальность поля `unique`.
* Поле posts не является колонкой. 
* Колонка, которая соответствует автоинкрементируемому значению в БД, аннотируется как `@GeneratedValue(strategy = GenerationType.IDENTITY)`
* Колонка, соответствующая `PRIMARY KEY` аннотируется `@Id`

```java
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID", nullable = false, unique = true)
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    @Column(name = "FIRST_NAME", nullable = false)
    public String getFirstName() {
        return firstName;
    }

    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }

    @Column(name = "LAST_NAME", nullable = false)
    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    @Column(name = "LOGIN", nullable = false, unique = true)
    public String getLogin() {
        return login;
    }

    public void setLogin(String login) {
        this.login = login;
    }
    @Column(name = "PASSWORD", nullable = false)
    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }
```

Связь между таблицами `User` и `Post` указывается через аннотацию `@OneToMany` для которой указывается режим связывания `fetch = FetchType.EAGER` и имя поля в таблице `Post` с которым идет связка `mappedBy = "user"`.
```java
    @OneToMany(fetch = FetchType.EAGER, mappedBy = "user")
    public Set<Post> getPosts() {
        return posts;
    }

    public void setPosts(Set<Post> posts) {
        this.posts = posts;
    }
```


#### Делаем тоже самое для таблицы Post
* добавляем поля таблицы (`id`, `dateTime`, `title`, `publication`)
* дл] поля dateTime используем тип данных `LocalDateTime` из библиотеки `org.joda.time.LocalDateTime`
* добавляем поле-связку с таблицей `User` (`private User user;`)
* генерируем пустой конструктор
* генерируем геттеры и сеттеры
* добавляем аннотации `@Table` и `@Column`
* добавляем аннотацию `@Type` для поля `dateTime` (`@Type(type="org.jadira.usertype.dateandtime.joda.PersistentLocalDateTime")`)
* добавляем связку между таблицами User и Post через аннотации `@ManyToOne(fetch = FetchType.EAGER)` и  `@JoinColumn(name = "USER_ID", nullable = false)`

```java
@Entity
@Table(name = "POST", schema = "JAVA_TASK")
public class Post {
    private Long id;
    private LocalDateTime dateTime;
    private User user;
    private String title;
    private String publication;

    public Post() {
    }

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID", nullable = false, unique = true)
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    @Column(name = "DATE_TIME", nullable = false)
    @Type(type="org.jadira.usertype.dateandtime.joda.PersistentLocalDateTime")
    public LocalDateTime getDateTime() {
        return dateTime;
    }

    public void setDateTime(LocalDateTime dateTime) {
        this.dateTime = dateTime;
    }

    @ManyToOne(fetch = FetchType.EAGER)
    @JoinColumn(name = "USER_ID", nullable = false)
    public User getUser() {
        return user;
    }

    public void setUser(User user) {
        this.user = user;
    }

    @Column(name = "TITLE", nullable = false, unique = false)
    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    @Column(name = "PUBLICATION", nullable = false, unique = false)
    public String getPublication() {
        return publication;
    }

    public void setPublication(String publication) {
        this.publication = publication;
    }
```


