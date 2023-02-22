API documentation is generated through the use of the [Spring REST Docs API specification Integration (aka restdocs-api-spec)](https://github.com/ePages-de/restdocs-api-spec), a [Spring Rest Docs](https://spring.io/projects/spring-restdocs) extension that builds an [OpenAPI](https://www.openapis.org/) or a [Postman collection](https://learning.postman.com/docs/sending-requests/intro-to-collections/) specification from its description, included in the controller tests. To see examples of how to document the API hop to one of the controller tests and read the API documentation wiki page (To Do).


# Generating the API specification
## With IntelliJ
Run the `openapi3` or `postman` gradle task to get either the OpenAPI specification or the Postman collection respectively.

## With the command line
Run the following command in your shell:

```bash
gradle openapi3
```

```bash
gradle postman
```

## Results
Find the OpenAPI specification under `build/api-spec/openapi3.json` after running the task or the resulting Postman collection under `build/api-spec/postman-collection.json`.


# How to document the API
As mentioned above, the API documentation is generated through the use of description embedded in the controller tests. To get the availabe documentation classes and methods make sure you read the [Documenting your API](https://docs.spring.io/spring-restdocs/docs/current/reference/htmlsingle/#documenting-your-api) section of the Spring REST Docs documentation and the [Usage with Spring Rest Docs](https://github.com/ePages-de/restdocs-api-spec#usage-with-spring-rest-docs) section of the restdocs-api-spec documentation. Keep in mind that most of the examples assume the usage of Spring boot with Java, but the same concepts apply to Spring with Kotlin. If you have any doubts, feel free to check the controller tests for examples.

## Adding new documentation tags
Tags are used to group the API endpoints in the generated specification. To add a new tag, add a mapping to the `tag-descriptions.yaml` file in the `src/docs` folder. The mapping should be in the form of `<tag name>: <tag description>`, where the tag name is the name of the tag and the tag description is a short description of the tag. The tag name should be the same as the one used in the `tag` method in the `resource` context.

```yaml
Events: Endpoints and operations for event management.
```

```kotlin
// Other imports ...

// ...

.andDo(
    document(
        "events/{ClassName}/{methodName}",
        snippets = arrayOf(
            resource(
                builder()
                    .summary("Get all the events")
                    .description(
                        """
                        The operation returns an array of events, allowing to easily retrieve all the created events.
                        This is useful for example in the frontend's event page, where events are displayed.
                        """.trimIndent(),
                    )
                    .responseSchema(eventPayloadSchema.Response().arraySchema())
                    .responseFields(eventPayloadSchema.Response().arrayDocumentedFields(responseOnlyEventFields))
                    .tag("Events") // <--- Tag name
                    .build(),
            ),
        ),
    ),
)
```

## Documenting JSON payloads
JSON payloads are documented using arrays of `FieldDescriptor` objects.

These are used in the context of the `resource.builder` method with the `requestFields` and `responseFields` as parameters, accompanied by the respective `com.epages.restdocs.apispec.Schema` object, that names the payload schema.

### Documenting a single field
These objects are created using the `fieldWithPath` method, which takes as parameter the path to the field as described in [JSON Field Paths](https://docs.spring.io/spring-restdocs/docs/current/reference/htmlsingle/#documenting-your-api-request-response-payloads-fields-json). Then the resulting object is modified using the [available methods](https://docs.spring.io/spring-restdocs/docs/current/api/org/springframework/restdocs/payload/FieldDescriptor.html) to add the desired documentation to the field. The field description is added setting the `description` property of the object (e.g. `fieldWithPath("name").description("The name of the event")`)

### Example without helpers
```kotlin
// Other imports ...
import com.epages.restdocs.apispec.MockMvcRestDocumentationWrapper.document
import com.epages.restdocs.apispec.ResourceDocumentation.parameterWithName
import com.epages.restdocs.apispec.ResourceDocumentation.resource
import com.epages.restdocs.apispec.ResourceSnippetParameters.Companion.builder
import org.springframework.http.MediaType
import org.springframework.restdocs.mockmvc.RestDocumentationRequestBuilders.get
import org.springframework.test.web.servlet.MockMvc
import org.springframework.test.web.servlet.result.MockMvcResultMatchers.content
import org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath
import org.springframework.test.web.servlet.result.MockMvcResultMatchers.status
// Other imports ...

// ...

val documentedFields = listOf<FieldDescriptor>(
    fieldWithPath("id").type(JsonFieldType.NUMBER).description("Event ID"),
    fieldWithPath("title").type(JsonFieldType.STRING).description("Event title"),
    fieldWithPath("description").type(JsonFieldType.STRING).description("Event description"),
    fieldWithPath("registerUrl").type(JsonFieldType.STRING).description("Link to the event registration").optional(),
    fieldWithPath("dateInterval.startDate").type(JsonFieldType.STRING).description("Event beginning date"),
    fieldWithPath("dateInterval.endDate").type(JsonFieldType.STRING).description("Event finishing date").optional(),
    fieldWithPath("location").type(JsonFieldType.STRING).description("Location for the event").optional(),
    fieldWithPath("category").type(JsonFieldType.STRING).description("Event category").optional(),
    fieldWithPath("thumbnailPath").type(JsonFieldType.STRING).description("Path for the event thumbnail image"),
    fieldWithPath("associatedRoles[]").description("Array of Roles/Activity associations"),
    fieldWithPath("associatedRoles[].*.role").type(JsonFieldType.OBJECT).description("Roles associated with the activity").optional(),
    fieldWithPath("associatedRoles[].*.activity").type(JsonFieldType.OBJECT).description("An activity that aggregates members with different roles").optional(),
    fieldWithPath("associatedRoles[].*.permissions").type(JsonFieldType.OBJECT).description("Permissions of someone with a given role for this activity").optional(),
    fieldWithPath("associatedRoles[].*.id").type(JsonFieldType.NUMBER).description("Id of the role/activity association").optional(),
)

mockMvc.perform(get("/events/{id}", testEvent.id))
                .andDo(
                    document(
                        "events/{ClassName}/{methodName}",
                        snippets = arrayOf(
                            resource(
                                builder()
                                    .summary("Get events by ID")
                                    .description(
                                        """
                                        This endpoint allows the retrieval of a single event using its ID.
                                        It might be used to generate the specific event page.
                                        """.trimIndent(),
                                    )
                                    .pathParameters(parameterWithName("id").description("ID of the event to retrieve"))
                                    .responseSchema("event-response")
                                    .responseFields(documentedFields)
                                    .tag("Events")
                                    .build(),
                            ),
                        ),
                    ),
                )
```

### Helper classes
To document JSON payloads helper classes were created to make the process a little easier.

They try to keep consistency in payload schema naming accross the controller test and the API specification, as well as to make documenting arrays of objects easier.

#### PayloadSchema
This class is used to document JSON payloads.

It takes the following parameters:
- `name`: The name of the shema.
- `documentedJsonFields`: Array of `FieldDescriptor` objects for the fields common to requests and responses of the payload to be documented.

It provides the following methods:
- `Request().schema()`: Returns the schema of the request payload.
- `Request().documentedFields(requestOnlyFields)`: Returns the fields of the request payload, adding the `requestOnlyFields` to the list of fields.
- `Response().schema()`: Returns the schema of the response payload.
- `Response().documentedFields(responseOnlyFields)`: Returns the fields of the response payload, adding the `responseOnlyFields` to the list of fields.
- `Response().arraySchema()`: Returns the schema of the response payload, assuming it is an array of the described payload objects.
- `Response().arrayDocumentedFields(responseOnlyFields)`: Returns the fields of the response payload, assuming it is an array of the described payload objects, adding the `responseOnlyFields` to the list of fields.

It is used in the following way:

```kotlin
// Other imports ...
import pt.up.fe.ni.website.backend.utils.documentation.PayloadSchema
// Other imports ...

// ...

// Fields described once per controller test class
private val eventFields = listOf<FieldDescriptor>(
        fieldWithPath("title").type(JsonFieldType.STRING).description("Event title"),
        fieldWithPath("description").type(JsonFieldType.STRING).description("Event description"),
        fieldWithPath("registerUrl").type(JsonFieldType.STRING).description("Link to the event registration").optional(),
        fieldWithPath("dateInterval.startDate").type(JsonFieldType.STRING).description("Event beginning date"),
        fieldWithPath("dateInterval.endDate").type(JsonFieldType.STRING).description("Event finishing date").optional(),
        fieldWithPath("location").type(JsonFieldType.STRING).description("Location for the event").optional(),
        fieldWithPath("category").type(JsonFieldType.STRING).description("Event category").optional(),
        fieldWithPath("thumbnailPath").type(JsonFieldType.STRING).description("Path for the event thumbnail image"),
        fieldWithPath("associatedRoles[]").description("Array of Roles/Activity associations"),
        fieldWithPath("associatedRoles[].*.role").type(JsonFieldType.OBJECT).description("Roles associated with the activity").optional(),
        fieldWithPath("associatedRoles[].*.activity").type(JsonFieldType.OBJECT).description("An activity that aggregates members with different roles").optional(),
        fieldWithPath("associatedRoles[].*.permissions").type(JsonFieldType.OBJECT).description("Permissions of someone with a given role for this activity").optional(),
        fieldWithPath("associatedRoles[].*.id").type(JsonFieldType.NUMBER).description("Id of the role/activity association").optional(),
)
private val eventPayloadSchema = PayloadSchema("event", eventFields)

// Fields only present in response payloads
private val responseOnlyEventFields = listOf<FieldDescriptor>(fieldWithPath("id").type(JsonFieldType.NUMBER).description("Event ID"))

// ...

mockMvc.perform(get("/events").accept(MediaType.APPLICATION_JSON))
                .andDo(
                    document(
                        "events/{ClassName}/{methodName}",
                        snippets = arrayOf(
                            resource(
                                builder()
                                    .summary("Get all the events")
                                    .description(
                                        """
                                        The operation returns an array of events, allowing to easily retrieve all the created events.
                                        This is useful for example in the frontend's event page, where events are displayed.
                                        """.trimIndent(),
                                    )
                                    .responseSchema(eventPayloadSchema.Response().arraySchema())
                                    .responseFields(eventPayloadSchema.Response().arrayDocumentedFields(responseOnlyEventFields))
                                    .tag("Events")
                                    .build(),
                            ),
                        ),
                    ),
                )
```

#### EmptyObjectSchema
This class is used to document empty JSON objects. It is used in the following way:

```kotlin
// Other imports ...
import pt.up.fe.ni.website.backend.utils.documentation.EmptyObjectSchema
// Other imports ...

// ...

mockMvc.perform(delete("/events/{id}", testEvent.id))
                .andDo(
                    document(
                        "events/{ClassName}/{methodName}",
                        snippets = arrayOf(
                            resource(
                                builder()
                                    .summary("Delete events")
                                    .description(
                                        """
                                        This operation deletes an event using its ID.
                                        """.trimIndent(),
                                    )
                                    .pathParameters(parameterWithName("id").description("ID of the event to delete"))
                                    .responseSchema(EmptyObjectSchema().Response().schema())
                                    .tag("Events")
                                    .build(),
                            ),
                        ),
                    ),
                )

```

#### ErrorSchema
This class is used to document error responses. It is used in the following way:

```kotlin
// Other imports ...
import pt.up.fe.ni.website.backend.utils.documentation.ErrorSchema
// Other imports ...

// ...

mockMvc.perform(delete("/events/{id}", 1234))
                .andDo(
                    document(
                        "events/{ClassName}/{methodName}",
                        snippets = arrayOf(
                            resource(
                                builder()
                                    .pathParameters(parameterWithName("id").description("ID of the event to delete"))
                                    .responseSchema(ErrorSchema().Response().schema())
                                    .responseFields(ErrorSchema().Response().documentedFields())
                                    .tag("Events")
                                    .build(),
                            ),
                        ),
                    ),
                )
```

### Helper methods
Some of these methods functionality was already present in the vanilla Spring REST Docs library, but, by using restdocs-api-spec, it is no longer possible to use them. This is why they were replicated here.

Other methods were added to make it easier to document the API.

#### `MutableList<FieldDescriptor>.addFieldsToPayloadBeneathPath`
To allow the reuse of already documented schemas an extension method was added to mutable lists of FieldDescriptors, making it possible to add the fields of a payload schema to the list of fields, beneath a given path.

It takes the following parameters:
- `path`: The path beneath which the fields of the payload schema will be added.
- `documentedJsonFields`: Array of `FieldDescriptor` objects for the fields.
- `optional`: Boolean indicating if the fields are optional.
- `ignored`: Boolean indicating if the fields should be ignored.

The method is aware if the documented fields path starts with a `[]`, not adding `.` in that case.

It is used in the following way:

```kotlin
// Other imports ...
import pt.up.fe.ni.website.backend.utils.documentation.DocumentationHelper.Companion.addFieldsToPayloadBeneathPath
// Other imports ...

// ...

 private val responseOnlyEventFields = mutableListOf<FieldDescriptor>(
        fieldWithPath("id").type(JsonFieldType.NUMBER).description("Event ID"),
        fieldWithPath("teamMembers").type(JsonFieldType.ARRAY).description("Array of members associated with the event"),
        fieldWithPath("associatedRoles[]").description("Array of Roles/Activity associations"),
        fieldWithPath("associatedRoles[].*.role").type(JsonFieldType.OBJECT).description("Roles associated with the activity").optional(),
        fieldWithPath("associatedRoles[].*.activity").type(JsonFieldType.OBJECT).description("An activity that aggregates members with different roles").optional(),
        fieldWithPath("associatedRoles[].*.permissions").type(JsonFieldType.OBJECT).description("Permissions of someone with a given role for this activity").optional(),
        fieldWithPath("associatedRoles[].*.id").type(JsonFieldType.NUMBER).description("Id of the role/activity association").optional(),
    ).addFieldsToPayloadBeneathPath(
        "teamMembers",
        AccountControllerTest.accountPayloadSchema.Response().arrayDocumentedFields(AccountControllerTest.responseOnlyAccountFields),
        optional = true,
    )
```
