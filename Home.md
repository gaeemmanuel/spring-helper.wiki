Spring-Helper is a very light weight framework to add filtering features to your Spring-Boot API in a reliable way, to do this it provides the minimal API.

1. It provides abstract classes for adding filtering features to your entities.

2. IT provides Spring configuration for dealing with URL configuration.



# Install Spring-Helper


## Maven

Add this dependency to your Spring-Boot project.
```xml
<dependency>
  <groupId>com.github.gcorporationcare</groupId>
  <artifactId>spring-helper</artifactId>
  <version>LATEST_RELEASE</version>
</dependency>
```

Refer this for other options/build tools


## Usage

Lets take a look at an example, you can find the source used for this tutorial [here](https://github.com/gcorporationcare/spring-helper-sample).
For our example, we will imagine an API describing shops with their products, the products' names can be browsed in different languages.

### Create your entities

Spring-Helper provide you with 2 different types of entities:

**1. Normal entities (extending the com.gcorp.entity.BaseEntity):**
They are similar to any Entity with the addition of audit fields (created, updated, createdBy, updatedBy).

**2. Translatable entities (extending the com.gcorp.entity.BaseTranslatableEntity):**
In addition to standard entities, this class add some logic to help you write classes which have some fields that can be browsed in different languages.

No matter which type you choose, you can use a useful set of annotations:

> @JsonFilter(FieldFilter.JSON_FILTER_NAME): Mandatory annotation for using field filtering.

> @InvalidWhen(expression): Used at level class, use this annotation by writing Java expression in order to validate your entity.
```java
/**
 * 
 * We want to trigger a validation exception when opening time is after closing
 * time
 *
 */
@InvalidWhen("opening != null && opening.isAfter(closing)")
public class Shop extends BaseEntity {
	@Column(name = OPENING_COLUMN)
	@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = SqlNamingConvention.ColumnUtils.API_TIME_FORMAT)
	private LocalTime opening;
	// -------------------------------------------------
	@Column(name = CLOSING_COLUMN)
	@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = SqlNamingConvention.ColumnUtils.API_TIME_FORMAT)
	private LocalTime closing;
}
```

> @AllOrNone(list_of_fields): Used at level class, use this annotation if some fields are consistent when not null together. For example, when we set opening time to our shop, we must also set closing time.
```java
/**
 * We also want opening and closing times to be both provided, or both empty
 *
 */
@AllOrNone(value = { Shop.OPENING_COLUMN, Shop.CLOSING_COLUMN })
public class Shop extends BaseEntity {
	@Column(name = OPENING_COLUMN)
	@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = SqlNamingConvention.ColumnUtils.API_TIME_FORMAT)
	private LocalTime opening;
	// -------------------------------------------------
	@Column(name = CLOSING_COLUMN)
	@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = SqlNamingConvention.ColumnUtils.API_TIME_FORMAT)
	private LocalTime closing;
}
```

> @DefaultField: Used at field level, this annotation help marking a given field as visible in API response by default when user did not specify anything. Some fields names are considered as keywords and are automatically considered as default fields: id, email, code, name. 
```java
public class Shop extends BaseEntity {
	/**
	 * Name, email and id are by default included in API responses No need to add
	 * the @DefaultField annotation
	 */
	// -------------------------------------------------
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	@Column(name = SqlNamingConvention.Column.ID)
	private Long id;
	// -------------------------------------------------
	@Column(name = Shop.NAME_COLUMN, nullable = false)
	@NotEmpty(message = I18nMessage.DataError.FIELD_REQUIRED, groups = { ValidationStep.Simple.class })
	@NotNull(message = I18nMessage.DataError.FIELD_REQUIRED, groups = { ValidationStep.Simple.class })
	private String name;
	// -------------------------------------------------
	@Column(name = Shop.EMAIL_COLUMN, nullable = false)
	@Email(message = I18nMessage.DataError.EMAIL_VALUE_EXPECTED, groups = { ValidationStep.Simple.class })
	@NotEmpty(message = I18nMessage.DataError.FIELD_REQUIRED, groups = { ValidationStep.Simple.class })
	@NotNull(message = I18nMessage.DataError.FIELD_REQUIRED, groups = { ValidationStep.Simple.class })
	private String email;

	/**
	 * Let's imagine we want the opening and closing fields to be available in API
	 * response, when the user did not specify anything, we just have to add the
	 * default field annotation.
	 */
	// -------------------------------------------------
	@DefaultField
	@Column(name = OPENING_COLUMN)
	@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = SqlNamingConvention.ColumnUtils.API_TIME_FORMAT)
	private LocalTime opening;
	// -------------------------------------------------
	@DefaultField
	@Column(name = CLOSING_COLUMN)
	@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = SqlNamingConvention.ColumnUtils.API_TIME_FORMAT)
	private LocalTime closing;
}
```

> @Configure(@FieldSort[]): Used at level class, use this annotation to decide a default sorting order of the given entity. You can access ManyToOne field by using dots.
```java
/**
 * We want the products to be browsed in the following order 1. Sorted by
 * ascending order of linked shop's name (we use the field and not the column's
 * name)<br/>
 * 2. Sorted by ascending order of names<br/>
 * 3. Sorted by highest prices<br/>
 */
@Configure(defaultSort = { @FieldSort("shop.name"), @FieldSort(Product.NAME_COLUMN),
		@FieldSort(value = Product.PRICE_COLUMN, ascending = false) })
public class Product extends BaseTranslatableEntity<ProductTranslation> {

	protected static final String TYPE_COLUMN = "type";
	protected static final String CODE_COLUMN = "code";
	protected static final String NAME_COLUMN = "name";
	protected static final String PRICE_COLUMN = "price";
	protected static final String SHOP_ID_COLUMN = "shop_id";
	protected static final String CURRENCY_COLUMN = "currency";
	protected static final String DESCRIPTION_COLUMN = "description";

	private static final long serialVersionUID = 1L;

	// -------------------------------------------------
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	@Column(name = SqlNamingConvention.Column.ID)
	private Long id;

	// -------------------------------------------------
	/**
	 * We will later add a possibility to create product from another.<br/>
	 * This field is computed and initialized only if null, so we do not want it to
	 * be copied to duplicate.
	 */
	@NotCopyable
	@Column(name = Product.CODE_COLUMN, nullable = false)
	private String code;
	// -------------------------------------------------
	@DefaultField
	@Column(name = Product.PRICE_COLUMN, nullable = false)
	private double price;
	// -------------------------------------------------
	@DefaultField
	@Convert(converter = MoneyCurrencyConverter.class)
	@Column(name = CURRENCY_COLUMN, nullable = false)
	@NotNull(message = I18nMessage.DataError.FIELD_REQUIRED, groups = { ValidationStep.Simple.class })
	private MoneyCurrency currency;
	// -------------------------------------------------
	@ManyToOne
	@JoinColumn(name = Product.SHOP_ID_COLUMN)
	private Shop shop;

        /**
	 * The @Translated annotation is needed on these fields in order to know which
	 * fields must be replaced on loading depending on user language
	 */
	// -------------------------------------------------
	@Translated
	@Column(name = Product.NAME_COLUMN, nullable = false)
	@NotEmpty(message = I18nMessage.DataError.FIELD_REQUIRED, groups = { ValidationStep.Simple.class })
	@NotNull(message = I18nMessage.DataError.FIELD_REQUIRED, groups = { ValidationStep.Simple.class })
	private String name;
	// -------------------------------------------------
	@Translated
	@Column(name = Product.DESCRIPTION_COLUMN, nullable = false)
	@NotEmpty(message = I18nMessage.DataError.FIELD_REQUIRED, groups = { ValidationStep.Simple.class })
	@NotNull(message = I18nMessage.DataError.FIELD_REQUIRED, groups = { ValidationStep.Simple.class })
	private String description;
}
```
Remark the @Translated annotation that is used to indicates that the name and description fields can be translated.

Find the full implementation of the entities and customized fields [here](https://github.com/gcorporationcare/spring-helper-sample/tree/master/src/main/java/com/gcorp/entity)

### Create the repositories

In order to use our feature which will allow us to filter records from database by using URL query parameters, we must make our repositories implements the com.gcorp.repository.BaseRepository. There is simply 3 steps to do so:

**1. Create an interface extending com.gcorp.repository.BaseRepository<Entity, ID>**
```java
/**
 * In order to add custom method in Spring repository, we need to write a custom
 * interface implementing our custom method. Here we want our repository to
 * inherit the findByFilters method
 *
 */
public interface CustomShopRepository extends BaseRepository<Shop, Long> {

}
```

**2. Create an class extending the abstract class extending com.gcorp.repository.impl.BaseRepositoryImpl<Entity, ID>**
```java
/**
 * We need to inherit default implementation of BaseRepository
 *
 */
public class ShopRepositoryImpl extends BaseRepositoryImpl<Shop, Long> {

}
```

**3. Create your standard JPA repository while extending your custom interface and JpaSpecification<Entity>. The later is provided by Spring Boot and will enable querying records by specifications.**
```java
/**
 * We can extends JPA interface extending PagingAndSortingRepository.<br/>
 * The extension of JpaSpecificationExecutor and CustomShopRepository are
 * mandatory.<br/>
 * The first one enables the use of specifications on our repository.<br/>
 * The second one will help us adding the custom method findByFilters which will
 * be used for generating dynamic specification from requested URL.
 */
public interface ShopRepository
		extends PagingAndSortingRepository<Shop, Long>, CustomShopRepository, JpaSpecificationExecutor<Shop> {

}
```
You can check the full implementations of repositories [here](https://github.com/gcorporationcare/spring-helper-sample/tree/master/src/main/java/com/gcorp/repository)

### Create your services and controllers

There is 4 type of services provided by Spring-Helper depending of your use cases:

**1. BaseSearchableService<E, ID, R>:**

Extends this class when you need filtering features while only being interested in read operations.
E represents your target entity, ID the type of its ID column, R the repository which deal with browing the record from database.

**2. BaseChildSearchableService<E, ID, P_ID, R>:**

This class is similar to the previous one, except that it is designed to access sub level records in a parent-child entities relationship.
In our previous implementations, the Product records are owned by a Shop through the foreign key shop_id.
In our final API, we will access products by their shop's ID: http://localhot:8080/shops/ID_SHOP/products.
E represents your target entity, ID the type of its ID column, R the repository which deal with browing the record from database, P_ID is the ID type of parent entity.

**3. BaseRegistrableService<E, ID, R>:**

If the searchable services deal with the Read of CRUD API, the Create, Update and Delete operations are implemented by the registrable services.
E represents your target entity, ID the type of its ID column, R the repository which deal with browing the record from database.

**4. BaseChildRegistrableService<E, ID, P_E, P_ID, R, P_R>:**

Just like the BaseChildSearchableService deals with the search operation at a sub level, BaseChildRegistrableService deals with create, update and delete operations in a parent-child relationship.
E represents your target entity, ID the type of its ID column, R the repository which deal with browing the record from database.
P_E represents the parent entity of your target, P_ID the type of its ID column, P_R the repository which deal with browing its records from database.


All these services have implement logic for allowing us to select which fields we want to retrieve when calling the API.
They service have a matching controller exposing the services methods as endpoint of our API: BaseSearchableController, BaseRegistrableController, BaseChildSearchableController and BaseChildRegistrableController.
Here, you can see some sample implementations for [services](https://github.com/gcorporationcare/spring-helper-sample/tree/master/src/main/java/com/gcorp/service) and [controllers](https://github.com/gcorporationcare/spring-helper-sample/tree/master/src/main/java/com/gcorp/controller).

Depending on which base service you extend, you will have to implements a set of methods that will be used to decide what a user can or cannot do through the corresponding endpoint.
```java
/**
 * Service for shops, we will enable read and write operations, but we will do
 * some test in order to avoid saving inconsistent data.
 *
 */
@Service
public class ShopService extends BaseRegistrableService<Shop, Long, ShopRepository> {

	@Autowired
	ShopRepository shopRepository;

	@Override
	public void canCreate(@NonNull Shop shop) {
		// Here we can do extra validation to verify the consistency of the data we're
		// trying to create
		// Let's imagine we do not want to create shop with numbers not being in same
		// area
		List<PhoneNumber> numbers = Arrays.asList(shop.getFax(), shop.getHome(), shop.getMobile());
		List<PhoneNumber> invalid = numbers.stream().filter(p -> !shop.getCountry().equals(p.getAreaCode()))
				.collect(Collectors.toList());
		if (invalid.isEmpty()) {
			return;
		}
		throw new RequestException("shop.not_same_area", HttpStatus.BAD_REQUEST);
	}

	@Override
	public void canDelete(@NonNull Shop shop) {
		// We want logged user only to be able to remove shops
		User currentUser = (User) Utils.getAuthenticatedUser();
		if (currentUser == null || !UserRole.ADMINISTRATOR.equals(currentUser.getRole())) {
			throw new RequestException(I18nMessage.RequestError.FORBIDDEN_OPERATION, HttpStatus.FORBIDDEN);
		}
	}

	@Override
	public void canUpdate(@NonNull Shop newShop, @NonNull Shop oldShop) {
		if (oldShop.getCountry().equals(newShop.getCountry())) {
			return;
		}
		// We do not want to relocate countries
		throw new RequestException("shop.cant_be_relocated", HttpStatus.FORBIDDEN);
	}

	@Override
	public ShopRepository repository() {
		return shopRepository;
	}

}
```

### Configure your Spring-Boot API

Spring-Helper provide you with basic Spring configuration for initializing the features described above; you just have to extends the com.gcorp.config.ApiConfig and override some methods in case you need to modify some default values (some header's name for example).
```java
@Configuration
public class WebConfig extends ApiConfig {
	/**
	 * We can override multiple parameters: <br/>
	 * RequestId header's name <br/>
	 * Search/field filters, language & page/size parameters name
	 */
	@Override
	protected String requestIdHeaderName() {
		return "Shop-Request-Id";
	}
}
```
In case you need to translate messages from your API, just add i18n/message_[lang].properties into src/main/resources folder of your project.



# Check your API

In order to test the features, you can download the full source code of our sample implementation [here](https://github.com/gcorporationcare/spring-helper-sample/archive/master.zip)
Once downloaded and unzipped, browse to the folder through command line and launch the API by entering: **mvn spring-boot:run**.
Now open your favorite browser and browse the url http://localhost:8080/swagger-ui.html.

**1. Field filtering:**

Thanks to the query parameter **fields**, you can decide which fields will be exposed in the API responses.

> http://localhost:8080/shops?fields=_all_: will browse the shop sand expose all existing fields.
```json
{
  "content": [
    {
      "created": "2021-02-28T00:05:23.0790+0000",
      "updated": "2021-02-28T00:05:23.0790+0000",
      "createdBy": "N/A",
      "updatedBy": "N/A",
      "id": 1,
      "name": "Shop Us",
      "email": "shop-us@mail.com",
      "opening": "08:00:00.0000",
      "closing": "18:00:00.0000",
      "country": {
        "code": "US",
        "name": "Etats-Unis",
        "displayName": "United States",
        "dialCode": 1
      },
      "fax": {
        "areaCode": {
          "code": "US",
          "name": "Etats-Unis",
          "displayName": "United States",
          "dialCode": 1
        },
        "extension": "1",
        "prefix": "1",
        "suffix": "1",
        "type": "FAX"
      },
      "home": {
        "areaCode": {
          "code": "US",
          "name": "Etats-Unis",
          "displayName": "United States",
          "dialCode": 1
        },
        "extension": "1",
        "prefix": "1",
        "suffix": "1",
        "type": "HOME"
      },
      "mobile": {
        "areaCode": {
          "code": "US",
          "name": "Etats-Unis",
          "displayName": "United States",
          "dialCode": 1
        },
        "extension": "1",
        "prefix": "1",
        "suffix": "1",
        "type": "MOBILE"
      }
    },
    {
      "created": "2021-02-28T00:05:23.6780+0000",
      "updated": "2021-02-28T00:05:23.6780+0000",
      "createdBy": "N/A",
      "updatedBy": "N/A",
      "id": 2,
      "name": "Shop Fr",
      "email": "shop-fr@mail.com",
      "opening": "08:00:00.0000",
      "closing": "18:00:00.0000",
      "country": {
        "code": "FR",
        "name": "France",
        "displayName": "France",
        "dialCode": 33
      },
      "fax": {
        "areaCode": {
          "code": "FR",
          "name": "France",
          "displayName": "France",
          "dialCode": 33
        },
        "extension": "1",
        "prefix": "1",
        "suffix": "1",
        "type": "FAX"
      },
      "home": {
        "areaCode": {
          "code": "FR",
          "name": "France",
          "displayName": "France",
          "dialCode": 33
        },
        "extension": "1",
        "prefix": "1",
        "suffix": "1",
        "type": "HOME"
      },
      "mobile": {
        "areaCode": {
          "code": "FR",
          "name": "France",
          "displayName": "France",
          "dialCode": 33
        },
        "extension": "1",
        "prefix": "1",
        "suffix": "1",
        "type": "MOBILE"
      }
    }
  ],
  "pageable": {
    "sort": {
      "sorted": false,
      "unsorted": true
    },
    "offset": 0,
    "pageNumber": 0,
    "pageSize": 20,
    "paged": true,
    "unpaged": false
  },
  "last": true,
  "totalPages": 1,
  "totalElements": 2,
  "size": 20,
  "number": 0,
  "sort": {
    "sorted": false,
    "unsorted": true
  },
  "numberOfElements": 2,
  "first": true
}
```

> http://localhost:8080/shops: will browse all shops and expose only default fields.
```json
{
  "content": [
    {
      "id": 1,
      "name": "Shop Us",
      "email": "shop-us@mail.com",
      "opening": "08:00:00.0000",
      "closing": "18:00:00.0000"
    },
    {
      "id": 2,
      "name": "Shop Fr",
      "email": "shop-fr@mail.com",
      "opening": "08:00:00.0000",
      "closing": "18:00:00.0000"
    }
  ],
  "pageable": {
    "sort": {
      "sorted": false,
      "unsorted": true
    },
    "offset": 0,
    "pageNumber": 0,
    "pageSize": 20,
    "paged": true,
    "unpaged": false
  },
  "last": true,
  "totalPages": 1,
  "totalElements": 2,
  "size": 20,
  "number": 0,
  "sort": {
    "sorted": false,
    "unsorted": true
  },
  "numberOfElements": 2,
  "first": true
}
```

> http://localhost:8080/shops?fields=+country,fax: will browse all shops and expose country and fax fields in addition to default fields.
```json
{
  "content": [
    {
      "id": 1,
      "name": "Shop Us",
      "email": "shop-us@mail.com",
      "opening": "08:00:00.0000",
      "closing": "18:00:00.0000",
      "country": {
        "code": "US",
        "name": "Etats-Unis",
        "displayName": "United States",
        "dialCode": 1
      },
      "fax": {
        "areaCode": {
          "code": "US",
          "name": "Etats-Unis",
          "displayName": "United States",
          "dialCode": 1
        },
        "extension": "1",
        "prefix": "1",
        "suffix": "1",
        "type": "FAX"
      }
    },
    {
      "id": 2,
      "name": "Shop Fr",
      "email": "shop-fr@mail.com",
      "opening": "08:00:00.0000",
      "closing": "18:00:00.0000",
      "country": {
        "code": "FR",
        "name": "France",
        "displayName": "France",
        "dialCode": 33
      },
      "fax": {
        "areaCode": {
          "code": "FR",
          "name": "France",
          "displayName": "France",
          "dialCode": 33
        },
        "extension": "1",
        "prefix": "1",
        "suffix": "1",
        "type": "FAX"
      }
    }
  ],
  "pageable": {
    "sort": {
      "sorted": false,
      "unsorted": true
    },
    "offset": 0,
    "pageNumber": 0,
    "pageSize": 20,
    "paged": true,
    "unpaged": false
  },
  "last": true,
  "totalPages": 1,
  "totalElements": 2,
  "size": 20,
  "number": 0,
  "sort": {
    "sorted": false,
    "unsorted": true
  },
  "numberOfElements": 2,
  "first": true
}
```

> http://localhost:8080/shops?fields=-name,country,fax,mobile,home: will browse all shops while removing listed fields from the exposed fields.
```json
{
  "content": [
    {
      "created": "2021-02-28T00:05:23.0790+0000",
      "updated": "2021-02-28T00:05:23.0790+0000",
      "createdBy": "N/A",
      "updatedBy": "N/A",
      "id": 1,
      "email": "shop-us@mail.com",
      "opening": "08:00:00.0000",
      "closing": "18:00:00.0000"
    },
    {
      "created": "2021-02-28T00:05:23.6780+0000",
      "updated": "2021-02-28T00:05:23.6780+0000",
      "createdBy": "N/A",
      "updatedBy": "N/A",
      "id": 2,
      "email": "shop-fr@mail.com",
      "opening": "08:00:00.0000",
      "closing": "18:00:00.0000"
    }
  ],
  "pageable": {
    "sort": {
      "sorted": false,
      "unsorted": true
    },
    "offset": 0,
    "pageNumber": 0,
    "pageSize": 20,
    "paged": true,
    "unpaged": false
  },
  "last": true,
  "totalPages": 1,
  "totalElements": 2,
  "size": 20,
  "number": 0,
  "sort": {
    "sorted": false,
    "unsorted": true
  },
  "numberOfElements": 2,
  "first": true
}
```

**2. Records filtering:**

Thanks to the query parameter **filters**, you can execute filter records from database that will be exposed.

> http://localhost:8080/shops?filters=name%2C%3A%2CUs: (URL encoded version of **name,:,Us**) equivalent to:
```sql
SELECT * FROM shop WHERE name LIKE '%Us%'
```

```json
{
  "content": [
    {
      "id": 1,
      "name": "Shop Us",
      "email": "shop-us@mail.com",
      "opening": "08:00:00.0000",
      "closing": "18:00:00.0000"
    }
  ],
  "pageable": {
    "sort": {
      "sorted": false,
      "unsorted": true
    },
    "offset": 0,
    "pageNumber": 0,
    "pageSize": 20,
    "paged": true,
    "unpaged": false
  },
  "last": true,
  "totalPages": 1,
  "totalElements": 1,
  "size": 20,
  "number": 0,
  "sort": {
    "sorted": false,
    "unsorted": true
  },
  "numberOfElements": 1,
  "first": true
}
```

> http://localhost:8080/shops/1/products?filters=shop.country%2C%3D%2CUS%3Btype%2C%3D%2CPREMIUM: You can execute join-type queries by accessing linked properties by using the dot character:
```sql
SELECT p.id
FROM product p
INNER JOIN shop s
 ON s.id=p.shop_id
WHERE p.type='PREMIUM' AND s.country='US';
```

```json
{
  "content": [
    {
      "id": 9,
      "code": "d234e2fe-9224-40f3-af95-44afda1843d6",
      "price": 0.9398947963088764,
      "currency": {
        "code": "USD",
        "symbol": "USD",
        "name": "US Dollar",
        "displayName": "US Dollar"
      },
      "type": "PREMIUM",
      "name": "US-produit-9"
    },
    {
      "id": 5,
      "code": "8d33c48f-b190-420c-ac60-496e6a4bfb73",
      "price": 0.705051594711122,
      "currency": {
        "code": "USD",
        "symbol": "USD",
        "name": "US Dollar",
        "displayName": "US Dollar"
      },
      "type": "PREMIUM",
      "name": "US-produit-5"
    },
    {
      "id": 10,
      "code": "979167df-cd2f-450d-8b31-e26683fe455d",
      "price": 0.5309712384907426,
      "currency": {
        "code": "USD",
        "symbol": "USD",
        "name": "US Dollar",
        "displayName": "US Dollar"
      },
      "type": "PREMIUM",
      "name": "US-produit-10"
    },
    {
      "id": 7,
      "code": "4a0b6c86-361c-4e27-9428-0bc20c975bfd",
      "price": 0.528481892698524,
      "currency": {
        "code": "USD",
        "symbol": "USD",
        "name": "US Dollar",
        "displayName": "US Dollar"
      },
      "type": "PREMIUM",
      "name": "US-produit-7"
    },
    {
      "id": 6,
      "code": "b7fe646b-660f-4802-9303-744f224ca533",
      "price": 0.18049405960589782,
      "currency": {
        "code": "USD",
        "symbol": "USD",
        "name": "US Dollar",
        "displayName": "US Dollar"
      },
      "type": "PREMIUM",
      "name": "US-produit-6"
    },
    {
      "id": 8,
      "code": "2616ff21-ab27-46ff-8362-665421e21038",
      "price": 0.07227940754320361,
      "currency": {
        "code": "USD",
        "symbol": "USD",
        "name": "US Dollar",
        "displayName": "US Dollar"
      },
      "type": "PREMIUM",
      "name": "US-produit-8"
    }
  ],
  "pageable": {
    "sort": {
      "sorted": false,
      "unsorted": true
    },
    "offset": 0,
    "pageNumber": 0,
    "pageSize": 20,
    "paged": true,
    "unpaged": false
  },
  "last": true,
  "totalPages": 1,
  "totalElements": 6,
  "size": 20,
  "number": 0,
  "sort": {
    "sorted": false,
    "unsorted": true
  },
  "numberOfElements": 6,
  "first": true
}
```
Remark the use of multiple filters by using the delimiter **;**.

You can find the full list of operators in the SearchFilterOperator enum found [here](https://github.com/gcorporationcare/spring-helper/blob/master/src/main/java/com/gcorp/domain/SearchFilter.java).

**3. Records translation:**

Records can be browsed in different languages by adding the query parameter **lang** in your requests.

> http://localhost:8080/shops/1/products/1?lang=en&fields=name%2Cdescription:
```json
{
  "id": 1,
  "code": "e863a3db-de55-470e-8782-5367d02d5d37",
  "price": 0,
  "name": "US-product-1",
  "description": "US-description-1"
}
```

> http://localhost:8080/shops/1/products/1?lang=fr&fields=name%2Cdescription:
```json
{
  "id": 1,
  "code": "e863a3db-de55-470e-8782-5367d02d5d37",
  "price": 0,
  "name": "US-produit-1",
  "description": "US-description-1"
}
```
Note that the name is the french version of product -> produit.

Enjoy it and let us know if you have any trouble by creating an issue to this repository.
