Startup API package provides it's core APIs through HTTP RESTful web services at `/api.php` URL.

Applications using Startup API can also expose it's functionality through a centralized API handler.

All endpoints registered with application instance are listed at `/api.php` URL, [interactive API console](https://github.com/StartupAPI/users/issues/179) is a feature for future development.

## Making calls
To make API calls, you need to provide a required endpoint slug as <code>call</code> parameter, for example:

    GET http://www.myapp.com/users/api.php?call=/startupapi/v1/user

which will provide information for a currently logged in user.

### Passing parameters
Each endpoint might accept additional parameters which are listed below the endpoint. For GET endpoints, you can just add URL-encoded parameters to a query string:

    GET http://www.myapp.com/users/api.php?call=/startupapi/v1/user&id=1

For methods that support request body (e.g. POST or PUT), you can send them in as a [form-url-encoded values](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms).

Parameters can be optional or required and some can also support multiple values, you can send multiple values for the same parameter, but just using it multiple times in the URL like:

    GET http://www.myapp.com/users/api.php?call=/startupapi/v1/user&id=1&id=2&id=3

#### Raw request bodies
Some endpoints might also accept content as raw request body, each endpoint is responsible for parsing and understanding the content of that body, if necessary.

#### Responses
Response of the call is a JSON object with `meta` value containing information about the request and `result` value containing the result of the API call.

```javascript
{
    "meta": {
        "call": "/startupapi/v1/user",
        "success": true,
        "params": []
    },
    "result": {
        "id": 1,
        "name": "Sergey Chernyshev"
    }
}
```

#### Errors
If API call is successful, `meta.success` property will be set to `true` and `result` will contain result of the call.

Otherwise, `meta.success` will be set to `false` and `meta.error` will contain error message, with optional error code in `meta.field`. In case of an error `result` will not be set.

HTTP response code will also be set to a corresponding error code.
```javascript
{
    "meta": {
        "call": "\/startupapi\/v1\/user",
        "success": false,
        "error": "[StartupAPI] No such user",
    }
}
```

***

## Implementing your own endpoints
Your application can expose it's own APIs through the same mechanism and benefit from all the authentication methods and handling infrastructure that is already built for Startup API's own infrastructure.

=== Implementing Endpoints ===
In order to implement your own endpoint you need to subclass <code>[https://github.com/StartupAPI/users/blob/master/classes/API/Endpoint.php \StartupAPI\API\Endpoint]</code> class or one of it's subclasses, e.g. <code>\StartupAPI\API\AuthenticatedEndpoint</code>.

==== Implement constructor ====
===== Call Parent's Constructor =====
In your implementation call parent's constructor and specify following parameters:
* <code>$slug</code> - URL-friendly ID that should start with the slash can contain slashes, dashes, latin letters and numbers, e.g. <code>/v1/student</code>
* <code>$description</code> - description of the endpoint to be displayed on documentation page

===== Set Endpoint Parameters =====
If your method supports parameters, you should register them in constructor by setting <code>$this->param</code> to an associative array of name-value pairs:
<source lang="php">
public function __construct() {
	parent::__construct('/v1/student', 'Create new student under specified account');

	$this->params = array(
		'account_id' => new \StartupAPI\API\Parameter("Account ID", 1),
		'name' => new \StartupAPI\API\Parameter("Student Name", "John Smith")
	});
</source>

==== Override <code>call()</code> method ====
Implementing the endpoint is as simple as overriding <code>call()</code> PHP method.

First line should be calling parent's <code>call()</code> method 
<source lang="php">
public function call($values, $raw_request_body = null) {
	parent::call($values);
	...
}
</source>

===== Getting User Object =====
If you subclassed <code>\StartupAPI\API\AuthenticatedEndpoint</code> then you can easily get currently authenticated [https://github.com/StartupAPI/users/blob/master/classes/User.php user] by capturing the value returned from parent's <code>call()</code> method.

<source lang="php">
public function call($values, $raw_request_body = null) {
	$user = parent::call($values);

	$name = $user->getName();
	...
}
</source>

==== Return value ====
Return value for the call is a simple nested associative array with any level of nesting.

It will be combined with some request-related metadata and returned as a value to <code>result</code> key in JSON payload.

==== ObjectNotFoundException ====
You can throw <code>ObjectNotFoundException</code> to indicate that object requested was not found in the system (will return 404)

==== Sample Implementation ====
<source lang="php">
namespace MyApp\API\Student;
class Create extends \StartupAPI\API\AuthenticatedEndpoint {

	public function __construct() {
		parent::__construct('/v1/student', 'Create new student under specified account');

		$this->params = array(
			'account_id' => new \StartupAPI\API\Parameter("Account ID", 1),
			'name' => new \StartupAPI\API\Parameter("Student Name", "John Smith")
		});
	}

	public function call($values, $raw_request_body = null) {
		$user = parent::call($values);

		return array(
			'id' => 42,
			'name' => 'Malcolm'
		);
	}

}
</source>

=== Register Your Endpoint ===
After you implemented an endpoint class, you need to register and instance of it with Startup API in your <code>users_config.php</code> file.

==== Create API Namespace ====
In order to register an endpoint, you first need to create an API Namespace object representing all of your calls:

<source lang="php">
require_once(__DIR__ . '/users/classes/API/EndpointNameSpace.php');
$my_api_namespace = new \StartupAPI\API\EndpointNameSpace('myapp', 'My app API', 'API endpoints for my application');
</source>

==== Register Endpoint Instance ====
<source lang="php">
require_once(__DIR__ . '/users/classes/API/Endpoint.php');
require_once(__DIR__ . '/classes/API/Student/Create.php');
\StartupAPI\API\Endpoint::register($my_api_namespace, 'GET', new \MyApp\API\Student\Create());
</source>
