Roles and generations play a crucial role in the revamp of our website. With our student branch being dynamic and having multiple roles that change on a yearly basis, roles and generations serve as the mechanism we have developed to effectively manage permissions for each role and keep track of who holds them now and each year. To achieve this, every role is linked to a specific generation or school year, and this information is maintained over time to create a yearbook of NIAEFEUP's members!

## Contents

- <a href="#understanding-the-model">Understanding the Model</a>
- <a href="#handling-roles">Handling Roles</a>
- <a href="#handling-generations">Handling Generations</a>
- <a href="#access-control">Access Control</a>

## Understanding the Model

In this section, we will delve into the conceptual model of the role system and its implementation within our application. The account and activity blocks are incomplete to simplify the diagram.

![roles-conceptual-model](https://github.com/NIAEFEUP/website-niaefeup-backend/assets/55768934/6d27ccb4-f748-43e8-acd0-fd613751db63)

The role system consists of the following components:

- **Permissions**: These are represented by a 64-bit number (`Long`) that contains information regarding available permissions, with one bit allocated for each permission.
- **Role**: A representation of a role within the system (e.g., President), which is associated with a specific generation and a set of permissions.
- **PerActivityRole**: As a part of a role, this component represents a set of permissions applicable exclusively to a single activity, such as a project or event.
- **Generation**: Identified by a school year, this component encompasses all the roles utilized during that academic year.

### Permissions

Permissions are represented by a 64-bit number (`Long`) that contains information regarding available permissions, with one bit allocated for each permission. Consequently, we can accommodate a maximum of 64 permissions, which is generally more than enough. However, it's worth noting that if the need arises, we can seamlessly transition to a larger data type for representation.

This is the approach adopted for storing permissions both in the database and their representation in the API. Nonetheless, to streamline operations, the application converts these into a set of discrete permissions, each represented by an integer. This transformation is facilitated through the implementation of an [Attribute Converter](https://www.baeldung.com/jpa-attribute-converters):

```kotlin
@Converter
class PermissionsConverter : AttributeConverter<Permissions, Long> {
    override fun convertToDatabaseColumn(attribute: Permissions) = attribute.toLong()
    override fun convertToEntityAttribute(dbData: Long) = Permissions.fromLong(dbData)
}
```

The current implementation of the extension functions is available within the `Permissions` class, which can be located as follows:

```kotlin
class Permissions(
    permissions: Collection<Permission> = emptyList()
) : MutableSet<Permission> by TreeSet(permissions) {

    companion object {
        fun fromLong(encoded: Long): Permissions {
            val decodedPermissions = Permission.values()
                .filter { perm ->
                    // To decide if the permission is present in the `encoded` Long,
                    // we need to see if the bits for those permissions are set (equal to 1)
                    // `encoded ushr n and 1L` returns the value of the `n`-th bit of `encoded`
                    val encodedBit = encoded ushr perm.bit and 1L
                    return@filter encodedBit == 1L
                }

            return Permissions(decodedPermissions)
        }
    }

    // To encode the permissions into a Long, we need to set the
    // corresponding bit to 1, if the permission is present
    // `1L shl n` returns a number whose binary representation has
    // a single 1 in the `n`-th position
    fun toLong() = fold(0L) { acc, perm ->
        acc or (1L shl perm.bit)
    }

    ...
}
```

In the provided example, the `by` keyword is utilized to delegate the implementation of `MutableSet` to the `TreeSet` class. This approach differs from direct inheritance from `TreeSet`, as it ensures that `permissions` remains a mutable set.

Lastly, the `Permission` enum serves as a comprehensive catalog of all the permissions accessible on the website, with each permission corresponding to its specific bit position. Presented below is a compact initial list, which will be expanded upon release:

```kotlin
enum class Permission(val bit: Int) {
    CREATE_ACCOUNT(0), VIEW_ACCOUNT(1), EDIT_ACCOUNT(2), DELETE_ACCOUNT(3),
    CREATE_ACTIVITY(4), VIEW_ACTIVITY(5), EDIT_ACTIVITY(6), DELETE_ACTIVITY(7),
    EDIT_SETTINGS(8), SUPERUSER(9)
}
```

### Roles

Roles symbolize positions held within NIAEFEUP, such as President or Recruit. Each role is linked to a particular generation and a set of permissions. In the following example, we will examine the existing model implementation and clarify the less evident fields:

```kotlin
@Entity
class Role(
    @JsonProperty(required = true)
    var name: String,

    @JsonProperty(required = true)
    @field:Convert(converter = PermissionsConverter::class)
    var permissions: Permissions,

    @JsonProperty(required = true)
    var isSection: Boolean,

    @ManyToMany(mappedBy = "roles")
    @JsonIgnore
    @OnDelete(action = OnDeleteAction.CASCADE) // Remove relationship, since this is the non-owner side
    val accounts: MutableList<@Valid Account> = mutableListOf(),

    @Id @GeneratedValue
    val id: Long? = null
) {
    @OneToMany(cascade = [CascadeType.ALL], fetch = FetchType.EAGER, mappedBy = "role")
    @JsonManagedReference
    val associatedActivities: MutableList<@Valid PerActivityRole> = mutableListOf()

    @JoinColumn
    @ManyToOne(fetch = FetchType.LAZY)
    @JsonBackReference
    lateinit var generation: Generation
}
```

- The `permissions` field is subject to conversion through the `PermissionsConverter`, as detailed previously.
- The `isSection` field serves to indicate whether the role should be presented as a section on the members' page.
- If any of the annotations are confusing, you can refer to the [[Models]] wiki page for clarification.

### Generations

Generations are simple objects identified by a school year and hold all of the roles utilized during that academic year. One should always take into consideration the current generation when handling access control or modifying roles and permissions.

This is the current implementation of the model:

```kotlin
@Entity
class Generation(
    @JsonProperty(required = true)
    @Column(unique = true)
    @field:SchoolYear
    var schoolYear: String,

    @Id @GeneratedValue
    val id: Long? = null
) {
    @OneToMany(cascade = [CascadeType.ALL], fetch = FetchType.EAGER, mappedBy = "generation")
    @JsonManagedReference
    @field:NoDuplicateRoles
    val roles: MutableList<@Valid Role> = mutableListOf()
}
```

## Handling Roles

## Handling Generations

## Access Control