It is possible to integrate [Titania](https://www.cgi.com/fi/fi/tuoteratkaisut/titania) to eVaka using HTTP API
where eVaka acts as the server and Titania as the client. API is organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer) and uses JSON-encoded requests and responses.

Integration consists two parts:

- update working time events (= staff attendance plans) into eVaka
- fetch stamped working time events (=staff attendances) from eVaka

## Authentication

HTTP Basic authentication header: `Authorization: Basic base64(user:pass)`

## Common error handling

HTTP response status codes are used to indicate an error:

| HTTP status code           | Description                                                                       |
| -------------------------- | --------------------------------------------------------------------------------- |
| 400 Bad Request            | Request body is incorrect, for example a required field is missing                |
| 401 Unauthorized           | Authentication header is not provided or it is incorrect                          |
| 403 Forbidden              | Authentication header is correct but the user doesn't have valid permissions      |
| 404 Not Found              | Request URL is incorrect                                                          |
| 405 Method Not Allowed     | Request method is incorrect, for example PUT was given but POST was expected      |
| 415 Unsupported Media Type | Request Content-Type header is incorrect, only application/json is supported      |

## Endpoints

### Update working time events

*PUT /api/internal/integration/titania/working-time-events*

| Request | Response |
| ------- | -------- |
| [json schema](../../tree/main/service/src/test/resources/titania/schema/titania-update-request-input.schema.json) | - |
| [example](../../tree/main/service/src/test/resources/titania/titania-update-request-valid-example-data.json)      | `{"message": "OK"}` |

Example (using local environment):

    curl \
        -u titania:titania \
        -X PUT \
        -H "Content-Type: application/json" \
        -d @titania-update-request-valid-example-data.json \
        http://localhost:9099/api/internal/integration/titania/working-time-events

#### Errors

##### Unknown employee number (400 Bad Request)

Request body contains employee number that cannot be found from eVaka database.

Example response body:

    {
        "detail": [
            {
                "errorcode": "101",
                "message": "Unknown employee number: 176716"
            }
        ],
        "faultactor": "/integration/titania/working-time-events",
        "faultcode": "Server",
        "faultstring": "multiple"
    }

##### Event date is out of given period (400 Bad Request)

Request body contains event date that is out of given period.

Example response body:

    {
        "detail": [
            {
                "errorcode": "102",
                "message": "Event date 2019-06-12 is out of period (2020-01-01 - 2020-12-31)"
            }
        ],
        "faultactor": "/integration/titania/working-time-events",
        "faultcode": "Server",
        "faultstring": "multiple"
    }

### Fetch stamped working time events

*POST /api/internal/integration/titania/stamped-working-time-events*

| Request | Response |
| ------- | -------- |
| [json schema](../../tree/main/service/src/test/resources/titania/schema/titania-get-request-input.schema.json) | [json schema](../../tree/main/service/src/test/resources/titania/schema/titania-get-request-output.schema.json) |
| [example](../../tree/main/service/src/test/resources/titania/titania-get-request-valid-example-data.json)      | [example](../../tree/main/service/src/test/resources/titania/titania-get-response-valid-example-data.json) |

Example (using local environment):

    curl \
        -u titania:titania \
        -X POST \
        -H "Content-Type: application/json" \
        -d @titania-get-request-valid-example-data.json \
        http://localhost:9099/api/internal/integration/titania/stamped-working-time-events
