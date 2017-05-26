
* [Languages availability manipulation](#languages-availability-manipulation)
----

# Languages availability manipulation

`PUT /api/v1/languages/{id}/strict`

## URL params
| Key | Required | Type | Example | Description |
|---|---|---|---|---|
| id | yes | string(3) | eng | Id is based on iso-639-2 standard |

## Header params
| Key | Required | Type | Description |
|---|---|---|---|
| Hc-Token | yes | string(255) | Token provided by [interactivesolutions/honeycomb-apps](/interactivesolutions/honeycomb-apps) package |

## Data params
| Key | Required | Type | Example | Description |
|---|---|---|---|---|
| content | optional | bool | 1 | Enable or disable content language. Which languages are available for content |
| front_end | optional | bool | 1 | Enable or disable Front End language. Which languages are available for user interface. |
| back_end | optional | bool | 1 | Enable or disable Front End language. Which languages will be available for system administrator |

### Examples

**Request**

	PUT /api/v1/languages/eng/strict

**Headers**

	Hc-Token:		3pIUfVeqsZnJhZCPBoBnlJHoc0Ued...

**Data**

	content:		1

**Response good**

	Status Code:		200 OK

```json
{
	"id": "eng",
	"language_family": "Indo-European",
	"language": "English",
	"native_name": "English",
	"iso_639_1": "en",
	"iso_639_2": "eng",
	"front_end": 1,
	"back_end": 0,
	"content": 1
}
```

**Response bad**

	Status Code:		400 Bad Request

```json
{
	"success": false,
	"id": "ERROR ID",
	"message": "ERROR MESSAGE"
}
```