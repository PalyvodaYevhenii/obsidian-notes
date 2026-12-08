
*(Конспект Главы 11 «Relationships» из «High-Performance Java Persistence»)*
#jpa #hibernate #relationships #performance #architecture  #java #jpa 
	
## 1. Основы связей и объектно-реляционное несоответствие (Impedance Mismatch)

### В реляционной базе данных
Любая связь между таблицами строится строго на **внешних ключах (Foreign Keys)**, которые всегда располагаются на **дочерней стороне (child-side)** и ссылаются на первичный ключ родительской таблицы. С точки зрения СУБД связи всегда **однонаправленные**: дочерняя строка знает о родителе, а родительская таблица ничего не знает о своих дочерних записях.

На уровне таблиц существуют 3 базовых типа связей:
1. **One-to-Many** — строка родительской таблицы связана с несколькими строками дочерней таблицы через столбец внешнего ключа.
2. **One-to-One** — частный случай one-to-many, где на внешний ключ дочерней таблицы наложено ограничение уникальности (`UNIQUE`), либо таблицы разделяют общий первичный ключ (`@MapsId`).
3. **Many-to-Many** — требует промежуточной таблицы (junction table) с двумя внешними ключами, ссылающимися на две независимые родительские таблицы.

### В объектной модели (JPA / Java)
В отличие от БД, в Java объекты могут ссылаться друг на друга в обоих направлениях:
* **Однонаправленная связь (Unidirectional)** — навигация возможна только с одной стороны.
* **Двунаправленная связь (Bidirectional)** — навигация возможна как от родителя к детям, так и от ребёнка к родителю.

Для отображения этих связей JPA предоставляет 5 ключевых аннотаций:
* `@ManyToOne` — дочерняя сторона (владелец внешнего ключа) в связи one-to-many.
* `@OneToMany` — родительская сторона в связи one-to-many.
* `@ElementCollection` — связь родительской сущности с коллекцией базовых типов (`String`, `Integer`, `BigDecimal`) или встраиваемых объектов (`@Embeddable`).
* `@OneToOne` — используется как на дочерней, так и на родительской стороне связи one-to-one.
* `@ManyToMany` — отображение связи many-to-many через промежуточную таблицу.

> [!important] Золотое правило производительности JPA
> Самые эффективные ассоциации в JPA всегда опираются на **дочернюю сторону** (`@ManyToOne` или `@OneToOne`), которая физически владеет внешним ключом и напрямую транслирует состояние объекта в SQL-запросы.

---

### Цена маппинга коллекций (Mapping Collections)

Хотя коллекции (`@OneToMany`, `@ManyToMany`, `@ElementCollection`) удобны для каскадирования изменений (`CascadeType`), они несут серьёзные риски:
* **Чувствительность к объёму данных:** коллекция стремится загрузить **все** дочерние записи целиком. На малых объёмах это незаметно, но при росте числа детей до сотен или тысяч загрузка всей коллекции становится узким местом.
* **Чувствительность к числу колонок:** сущности загружаются полностью со всеми полями, что увеличивает сетевой трафик и потребление памяти.
* **Иллюзия ленивой загрузки:** `FetchType.LAZY` лишь откладывает проблему — при первом обращении к коллекции Hibernate всё равно выгрузит все элементы разом (режим *extra-lazy* является лишь частичным обходным путём).

> [!tip] Рекомендация по проектированию
> Не маппите коллекции «на всякий случай». Пока не известен реальный размер дочернего набора в продакшене, лучше обойтись однонаправленным `@ManyToOne` и использовать явные JPQL/SQL-запросы с проекциями (DTO) и пагинацией.

---

## 2. `@ManyToOne`

Самый естественный и производительный тип связи в JPA, так как он напрямую соответствует реляционной модели: внешний ключ контролируется дочерней сущностью (`PostComment`).

```java
@Entity
@Table(name = "post_comment")
public class PostComment {

    @Id
    @GeneratedValue
    private Long id;

    private String review;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "post_id")
    private Post post;
}
```

**Как работает SQL:**
* При сохранении комментария с установленным `post` генерируется один чистый `INSERT INTO post_comment (post_id, review, id) VALUES (1, 'My review', 2)`.
* При обнулении ссылки `comment.setPost(null)` выполняется один прямой `UPDATE post_comment SET post_id = NULL, ... WHERE id = 2`.
* Никаких промежуточных таблиц и лишних запросов.

> [!warning] Не забывайте про `FetchType.LAZY`
> По умолчанию у `@ManyToOne` стоит `FetchType.EAGER`! Всегда явно указывайте `fetch = FetchType.LAZY`, чтобы избежать проблемы `N+1` при выборке дочерних записей.

---

## 3. `@OneToMany`

### 3.1. Bidirectional `@OneToMany` (Эталонный подход)
Сочетает `@ManyToOne` на дочерней стороне (владелец внешнего ключа) и `@OneToMany(mappedBy = "post")` на родительской стороне.

```java
// В классе Post (родитель)
@OneToMany(
    mappedBy = "post",
    cascade = CascadeType.ALL,
    orphanRemoval = true
)
private List<PostComment> comments = new ArrayList<>();

// Вспомогательные методы для синхронизации обеих сторон связи в памяти
public void addComment(PostComment comment) {
    comments.add(comment);
    comment.setPost(this);
}

public void removeComment(PostComment comment) {
    comments.remove(comment);
    comment.setPost(null);
}
```

**Почему это эталон для коллекций:**
* `mappedBy = "post"` говорит Hibernate, что внешним ключом управляет поле `post` в `PostComment` — не создаётся промежуточная таблица и не выполняются лишние `UPDATE` после вставки.
* Обязательно синхронизируйте обе стороны связи через `addComment()` / `removeComment()`, иначе кэш первого уровня (Persistence Context) окажется в несогласованном состоянии.

### 3.2. Unidirectional `@OneToMany` (Антипаттерн)

#### Вариант А: без `mappedBy` и без `@JoinColumn`
Если объявить однонаправленную коллекцию только с `@OneToMany`:

```java
@OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
private List<PostComment> comments = new ArrayList<>();
```

**Что происходит на уровне БД и SQL:**
* По умолчанию JPA считает такую связь аналогом many-to-many и **создаёт лишнюю промежуточную таблицу** `post_post_comment` с двумя внешними ключами (`post_id` и `comments_id`).
* При добавлении комментария выполняются **два `INSERT`-запроса** вместо одного: сначала в `post_comment`, а затем в `post_post_comment`.
* При удалении одного комментария из середины коллекции Hibernate часто удаляет **все строки** из `post_post_comment` для данного `post_id` и заново вставляет оставшиеся!

---

#### Вариант Б: однонаправленный `@OneToMany` с `@JoinColumn`
Чтобы избавиться от промежуточной таблицы, можно добавить `@JoinColumn` на родительской стороне:

```java
@OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
@JoinColumn(name = "post_id")
private List<PostComment> comments = new ArrayList<>();
```

**Почему это всё равно плохо для производительности:**
* Промежуточная таблица исчезает, но `PostComment` всё ещё не знает о `Post` в Java-коде.
* При сохранении родителя с 3 комментариями Hibernate сначала вставляет дочерние строки с `post_id = NULL`, а затем выполняет **3 отдельных `UPDATE`** (и полностью **ломает JDBC batching**):
  ```sql
  INSERT INTO post (title, id) VALUES ('First post', 1);
  INSERT INTO post_comment (review, id) VALUES ('Review 1', 2);
  INSERT INTO post_comment (review, id) VALUES ('Review 2', 3);
  UPDATE post_comment SET post_id = 1 WHERE id = 2;
  UPDATE post_comment SET post_id = 1 WHERE id = 3;
  ```
* Колонка `post_id` в таблице `post_comment` не может иметь ограничение `NOT NULL` на уровне БД (если не добавить `nullable = false` в `@JoinColumn`, что ещё сильнее усложняет генерацию SQL при удалении).

> [!warning] Итог по `@OneToMany`
> Никогда не используйте однонаправленный `@OneToMany`. Если нужна навигация от родителя к детям — делайте связь **двунаправленной** (`Bidirectional @OneToMany` + `@ManyToOne`). Если коллекция в родителе не нужна — оставьте только **однонаправленный `@ManyToOne`** на дочерней стороне.

### 3.3. Ordered Unidirectional `@OneToMany` (`@OrderColumn`)

Добавление `@OrderColumn` материализует индекс каждого элемента Java-списка (`List`) в отдельной целочисленной колонке в базе данных (в промежуточной таблице или в дочерней таблице, если используется `@JoinColumn`).

```java
@OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
@OrderColumn(name = "entry_idx")
private List<PostComment> comments = new ArrayList<>();
```

#### Отличие `@OrderColumn` от `@OrderBy`

| Аннотация | Где живёт порядок | Как работает SQL | Накладные расходы |
| :--- | :--- | :--- | :--- |
| **`@OrderBy`** | Динамически при чтении (по существующему полю, например `@OrderBy("createdOn ASC")`) | Добавляет `ORDER BY created_on ASC` в `SELECT` | Минимальные (рекомендуемый вариант для сортировки) |
| **`@OrderColumn`** | Физически хранится в отдельной колонке (`0, 1, 2...`) | При вставке/удалении/перестановке поддерживает непрерывную индексацию (`UPDATE`) | Высокие при изменении порядка в середине списка |

#### Влияние на операции вставки и удаления
* **При добавлении в конец:** индекс (`entry_idx`) записывается сразу в `INSERT`, без дополнительных `UPDATE`.
* **При удалении с хвоста списка (`comments.remove(last)`):** выполняется один точечный `DELETE` из junction-таблицы и `DELETE` дочерней сущности — индексы остальных элементов не меняются.
* **При удалении из начала или середины (`comments.remove(0)`):** чтобы устранить «дыру» в нумерации `0, 1, 2...` и синхронизировать порядок с `List` в памяти, Hibernate вынужден выполнить серию `UPDATE` (или пересоздать строки в junction-таблице) для сдвига индексов всех последующих элементов.

> [!tip] Когда использовать `@OrderColumn`
> Применяйте `@OrderColumn` только тогда, когда порядок элементов задаётся пользователем вручную (например, плейлист, шаги сценария, сортировка карточек на доске) и не вычисляется по дате или имени. Во всех остальных случаях используйте `@OrderBy` или сортировку в JPQL-запросе.

---
### 3.4. `@ElementCollection`

Используется для хранения коллекций базовых типов (`String`, `Integer`, `UUID`, `Enum`) или встраиваемых объектов (`@Embeddable`), которые **не являются самостоятельными сущностями (`@Entity`)** и не имеют собственного первичного ключа.

```java
@Entity
@Table(name = "post")
public class Post {

    @Id
    @GeneratedValue
    private Long id;

    @ElementCollection
    @CollectionTable(
        name = "post_tags",
        joinColumns = @JoinColumn(name = "post_id")
    )
    @Column(name = "tag_name")
    private List<String> tags = new ArrayList<>();
}
```

#### Как это устроено на уровне БД
* Для коллекции создаётся отдельная дочерняя таблица (`post_tags`), связанная с родительской через внешний ключ (`post_id`), но **без собственного `@Id`**.
* Жизненный цикл элементов полностью привязан к родителю (аналог `CascadeType.ALL` + `orphanRemoval = true`).
* Загрузка по умолчанию — **`FetchType.LAZY`**.

#### Главная ловушка производительности (`List` без `@OrderColumn`)
Если маппить `@ElementCollection` как `List` (или `Bag`) без `@OrderColumn`, у строк в таблице `post_tags` нет уникального идентификатора:
* При добавлении одного элемента в конец Hibernate выполняет один `INSERT`.
* Но **при удалении или изменении хотя бы одного элемента** Hibernate не может точечно выполнить `DELETE ... WHERE id = ?`, поэтому он делает:
  1. `DELETE FROM post_tags WHERE post_id = 1` (удаляет **все** строки родителя!).
  2. `INSERT INTO post_tags ...` (заново вставляет все оставшиеся элементы коллекции).

> [!tip] Как оптимизировать `@ElementCollection`
> 1. Если элементы уникальны и порядок не важен — используйте **`Set<T>`** вместо `List<T>` (Hibernate сформирует составной первичный ключ `(post_id, tag_name)` и сможет удалять строки точечно по значению).
> 2. Если порядок важен и список часто меняется — добавьте **`@OrderColumn`** (тогда первичным ключом станет `(post_id, order_idx)`).
> 3. Если коллекция большая или к элементам нужно обращаться отдельно — превратите её в полноценную дочернюю **`@Entity`** с двусторонним `@OneToMany` + `@ManyToOne`.

---

## 4. `@OneToOne`

### 4.1. Unidirectional `@OneToOne` и паттерн `@MapsId` (Эталонный подход)

На стороне дочерней сущности (`PostDetails`) связь `@OneToOne` работает аналогично `@ManyToOne` — внешний ключ физически находится в дочерней таблице.

#### Проблема обычного подхода
Если у таблицы `post_details` есть собственный сгенерированный `id` и отдельная колонка `post_id` (FK с ограничением `UNIQUE`):
* В БД приходится поддерживать **два B-Tree индекса** (один на `PRIMARY KEY (id)`, второй на `UNIQUE (post_id)`), что увеличивает расход памяти и замедляет вставку.
* Чтобы получить `PostDetails` по известному `Post`, приходится выполнять отдельный JPQL-запрос (`WHERE pd.post.id = :postId`) в обход кэша первого и второго уровней.

#### Решение — Derived Identifiers (`@MapsId`)
Аннотация `@MapsId` заставляет дочернюю сущность **разделять общий первичный ключ (Shared Primary Key)** с родительской сущностью (`Post`), поэтому `@GeneratedValue` в `PostDetails` больше не нужен:

```java
@Entity
@Table(name = "post_details")
public class PostDetails {

    @Id
    private Long id; // Значение копируется из post.getId()

    @Column(name = "created_on")
    private LocalDateTime createdOn;

    @Column(name = "created_by")
    private String createdBy;

    @OneToOne(fetch = FetchType.LAZY)
    @MapsId
    @JoinColumn(name = "id") // Опционально, по умолчанию имя будет post_id
    private Post post;
}
```

**На уровне БД (`post_details`):**
```sql
CREATE TABLE post_details (
    id bigint PRIMARY KEY REFERENCES post(id),
    created_on timestamp,
    created_by text
);
```

#### Преимущества Shared Primary Key (`@MapsId`)
1. **Единый ключ:** первичный ключ `post_details.id` одновременно является и внешним ключом на `post.id`.
2. **Экономия памяти и дискового пространства:** требуется только **один индекс** вместо двух.
3. **Прямой доступ и L2-кэш:** `PostDetails` можно загрузить через `entityManager.find(PostDetails.class, post.getId())` (или `repository.findById(post.getId())`) без написания JPQL-запроса, напрямую задействуя кэш первого и второго уровней.

> [!warning] Ловушка двустороннего `@OneToOne` (`mappedBy`)
> Избегайте добавления `@OneToOne(mappedBy = "post")` в родительский класс `Post`:
> * Даже при указании `fetch = FetchType.LAZY` Hibernate **не может сделать родительскую сторону ленивой** без bytecode enhancement — он не знает, есть ли запись в `post_details` (нужно ли положить в поле `null` или прокси), поэтому при загрузке `Post` всегда делает лишний `SELECT` (или `LEFT JOIN`) в `post_details`.
> * Однонаправленный `@OneToOne` с `@MapsId` на дочерней стороне полностью решает эту проблему.

---
### 4.2. Bidirectional `@OneToOne` и ловушка `FetchType.LAZY`

Если добавить ссылку на дочернюю сущность на стороне родителя (`Post`):

```java
@Entity
@Table(name = "post")
public class Post {

    @Id
    @GeneratedValue
    private Long id;

    @OneToOne(
        mappedBy = "post",
        cascade = CascadeType.ALL,
        fetch = FetchType.LAZY,
        optional = false
    )
    private PostDetails details;

    public void setDetails(PostDetails details) {
        if (details == null) {
            if (this.details != null) {
                this.details.setPost(null);
            }
        } else {
            details.setPost(this);
        }
        this.details = details;
    }
}
```

> [!danger] Почему `FetchType.LAZY` не работает на стороне родителя
> При загрузке `Post` Hibernate **игнорирует `FetchType.LAZY`** и всегда выполняет дополнительный `SELECT` к таблице `post_details` (а при загрузке списка из `N` постов провоцирует классическую проблему **`N+1` запросов**).
>
> **Причина:** в таблице `post` нет внешнего ключа на `post_details`. Чтобы решить, присвоить полю `details` значение `null` или Proxy-объект (которому обязательно нужен первичный ключ), Hibernate вынужден обратиться к таблице `post_details`. Даже указание `optional = false` не отменяет этот запрос.

#### Как это можно обойти (и почему лучше не усложнять)
* **Bytecode Enhancement (инструментирование байткода):** можно подключить плагин сборки (`hibernate-enhance-maven-plugin` или Gradle-плагин) с опцией `enableLazyInitialization = true`. Тогда Hibernate перехватит обращение к полю `details` на уровне байткода класса и отложит `SELECT` до реального вызова `post.getDetails()`.
* **Почему однонаправленный `@OneToOne` с `@MapsId` лучше:** он даёт такой же быстрый доступ к деталям через `entityManager.find(PostDetails.class, post.getId())` без усложнения сборки проекта и без риска скрытых `N+1` запросов.

---
## 5. `@ManyToMany`

### 5.1. Классический `@ManyToMany` (Unidirectional и Bidirectional)

Связь `@ManyToMany` отображается через промежуточную таблицу (junction table, например `post_tag`), которая описывается аннотацией `@JoinTable` на стороне владельца связи (owner side).

```java
@Entity
@Table(name = "post")
public class Post {

    @Id
    @GeneratedValue
    private Long id;

    @ManyToMany(cascade = { CascadeType.PERSIST, CascadeType.MERGE })
    @JoinTable(
        name = "post_tag",
        joinColumns = @JoinColumn(name = "post_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id")
    )
    private Set<Tag> tags = new HashSet<>();

    public void addTag(Tag tag) {
        tags.add(tag);
        tag.getPosts().add(this);
    }

    public void removeTag(Tag tag) {
        tags.remove(tag);
        tag.getPosts().remove(this);
    }
}

// На обратной стороне (Bidirectional)
@Entity
@Table(name = "tag")
public class Tag {

    @Id
    @GeneratedValue
    private Long id;

    private String name;

    @ManyToMany(mappedBy = "tags")
    private Set<Post> posts = new HashSet<>();
}
```

#### Критически важные правила для `@ManyToMany`

1. **Никогда не используйте `CascadeType.ALL` и `CascadeType.REMOVE`:**
   Если поставить `CascadeType.REMOVE` (или `ALL`), удаление одного `Post` запустит каскадное удаление всех связанных `Tag`, на которые могут ссылаться сотни других постов (или упадёт по нарушению внешнего ключа). Используйте только `{ CascadeType.PERSIST, CascadeType.MERGE }`.
2. **Используйте `Set<T>` вместо `List<T>`:**
   * При использовании `List` (неупорядоченного Bag) удаление **одного** тега из поста (`post.removeTag(tag)`) заставляет Hibernate выполнить `DELETE FROM post_tag WHERE post_id = 1` (удалить **все** связи поста) и затем заново вставить (`INSERT`) оставшиеся связи!
   * При использовании **`Set`** таблица `post_tag` получает составной первичный ключ `(post_id, tag_id)`, и Hibernate выполняет один точечный запрос:
     ```sql
     DELETE FROM post_tag WHERE post_id = 1 AND tag_id = 2;
     ```
3. **Переопределите `equals()` и `hashCode()` для `Set`:**
   Так как сущности хранятся в `HashSet`, для `Tag` (и `Post`) нужно корректно реализовать `equals()` и `hashCode()` (например, по бизнес-ключу `@NaturalId` вроде `name`, либо с учётом прокси-классов Hibernate, если используется суррогатный `@Id`).

---

### 5.2. Эталонная альтернатива: две связи `@OneToMany` через сущность-связку

Чтобы получить полный контроль над промежуточной таблицей `post_tag` (добавлять в неё дополнительные колонки, такие как `created_on`, или настраивать поведение SQL при удалении и вставке), её моделируют как полноценную JPA-сущность **`PostTag`** с составным первичным ключом (`@EmbeddedId`) и двумя связями `@ManyToOne` + `@MapsId`.

```java
// 1. Составной первичный ключ (@Embeddable)
@Embeddable
public class PostTagId implements Serializable {

    @Column(name = "post_id")
    private Long postId;

    @Column(name = "tag_id")
    private Long tagId;

    public PostTagId() {}

    public PostTagId(Long postId, Long tagId) {
        this.postId = postId;
        this.tagId = tagId;
    }

    // Обязательно корректно реализовать equals() и hashCode() по postId и tagId
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof PostTagId that)) return false;
        return Objects.equals(postId, that.postId) && Objects.equals(tagId, that.tagId);
    }

    @Override
    public int hashCode() {
        return Objects.hash(postId, tagId);
    }
}

// 2. Промежуточная сущность-связка (Post <-> PostTag <-> Tag)
@Entity
@Table(name = "post_tag")
public class PostTag {

    @EmbeddedId
    private PostTagId id;

    @ManyToOne(fetch = FetchType.LAZY)
    @MapsId("postId")
    private Post post;

    @ManyToOne(fetch = FetchType.LAZY)
    @MapsId("tagId")
    private Tag tag;

    @Column(name = "created_on")
    private LocalDateTime createdOn = LocalDateTime.now();

    public PostTag() {}

    public PostTag(Post post, Tag tag) {
        this.post = post;
        this.tag = tag;
        this.id = new PostTagId(post.getId(), tag.getId());
    }

    // Обязательно реализовать equals() и hashCode() по id (или post + tag)
}

// 3. Родительская сущность Post
@Entity
@Table(name = "post")
public class Post {

    @Id
    @GeneratedValue
    private Long id;

    @OneToMany(
        mappedBy = "post",
        cascade = CascadeType.ALL,
        orphanRemoval = true
    )
    private List<PostTag> tags = new ArrayList<>();

    public void addTag(Tag tag) {
        PostTag postTag = new PostTag(this, tag);
        tags.add(postTag);
        tag.getPosts().add(postTag);
    }

    public void removeTag(Tag tag) {
        for (Iterator<PostTag> iterator = tags.iterator(); iterator.hasNext(); ) {
            PostTag postTag = iterator.next();
            if (postTag.getPost().equals(this) && postTag.getTag().equals(tag)) {
                iterator.remove();
                postTag.getTag().getPosts().remove(postTag);
                postTag.setPost(null);
                postTag.setTag(null);
            }
        }
    }
}

// 4. Вторая родительская сущность Tag
@Entity
@Table(name = "tag")
public class Tag {

    @Id
    @GeneratedValue
    private Long id;

    private String name;

    @OneToMany(
        mappedBy = "tag",
        cascade = CascadeType.ALL,
        orphanRemoval = true
    )
    private List<PostTag> posts = new ArrayList<>();
}
```

#### Почему этот подход считается эталонным в High-Performance JPA
* **Точечный SQL при любых изменениях:** даже при использовании `List<PostTag>` удаление связи вызывает один прямой `DELETE FROM post_tag WHERE post_id = ? AND tag_id = ?` без удаления и перезаписи остальных тегов поста.
* **Расширяемость схемы:** в `PostTag` можно легко добавить метаданные самой связи (`created_on`, `created_by`, роль и т.д.), что невозможно в классическом `@ManyToMany`.
* **Полный контроль над запросами:** можно писать прямые JPQL/Criteria-запросы к `PostTag` (например, выбирать статистику по тегам или проверять наличие связи без загрузки коллекций `Post` и `Tag`).

---

## Итоговая шпаргалка по выбору связей (Глава 11)

| Тип связи | Что использовать (Best Practice) | Чего избегать (Anti-patterns) |
| :--- | :--- | :--- |
| **Many-to-One** | Однонаправленный `@ManyToOne(fetch = FetchType.LAZY)` + `@JoinColumn` | Оставлять `FetchType.EAGER` по умолчанию |
| **One-to-Many** | Двунаправленный `@OneToMany(mappedBy = ...)` + `@ManyToOne` (только если коллекция реально нужна) | Однонаправленный `@OneToMany` (с `@JoinColumn` или без него) |
| **ElementCollection** | `Set<T>` или `List<T>` с `@OrderColumn` (для небольших списков) | `List<T>` без `@OrderColumn` (перезаписывает всю таблицу при удалении элемента) |
| **One-to-One** | Однонаправленный `@OneToOne(fetch = FetchType.LAZY)` + `@MapsId` на дочерней стороне | Двунаправленный `@OneToOne(mappedBy = ...)` (ломает `LAZY` и вызывает `N+1`) |
| **Many-to-Many** | Две связи `@OneToMany` через сущность-связку с `@EmbeddedId` + `@MapsId` (или `@ManyToMany` через `Set<T>`) | `@ManyToMany` с `List<T>` или с `CascadeType.REMOVE` / `CascadeType.ALL` |
