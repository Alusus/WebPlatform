# WebPlatform

[[عربي]](be_endpoints.ar.md)

[[Back]](../README.md)

## Creating BackEnd Endpoints

We create backend endpoints by writing a regular function and add `beEndpoint` modifier to it.
The function should receive a single argument, which is a `Http.Connection` pointer and it should
use it to read the request data and send the response.

This modifier needs the following arguments:

`method` The HTTP method of the endpoint.

`uri` The route of the endpoint on the server.

### Example

```
// a backend endpoint with the given route that accept GET method
// this endpoint used to retrieve the messages
@beEndpoint["GET", "/messages"]
func getMessages (conn: ptr[Http.Connection]) {
    // concatenate the messages with a line break between them.
    var response: String = String.merge(messages, "<br>");
    // add the required headers
    Http.print(conn, "HTTP/1.1 200 Ok\r\n");
    Http.print(conn, "Content-Type: text/plain\r\n");
    Http.print(conn, "Cache-Control: no-cache\r\n");
    Http.print(conn, "Content-Length: %d\r\n\r\n", response.getLength());
    // add the buffer content which contains the messages
    Http.print(conn, response.buf);
}
```

Note in our example how we defined a function that accept a connection and send the response by
calling `Http.print`. First, we send the appropriate headers followed by the response body.

Also, we added the modifier to this function and set the accepted method to `GET`, and gave
our endpoint the route `/messages`.


## How the Request URI Is Compared

The server decodes the request URI (`%XX` sequences) **before** WebPlatform compares it with your
endpoints. All comparisons, and all route params (see below), work on the decoded text. This means:

* Write endpoint URIs in plain, decoded form, e.g. `/مستند/ab` or `/hello world`. Don't percent-encode
  them yourself: an endpoint written as `/%D9%85/ab` will never match a normal request.
* Matching is exact. A trailing slash matters: `/users/` and `/users` are different endpoints.

## Route Templates

An endpoint URI can contain params written as `{name}`. A param matches a whole path segment or part
of one: it can be empty, but it never contains `/`. Fixed text can sit around a param in the same
segment, e.g. `/files/{name}.json` or `/users/user-{id}`. Each path segment can hold at most one param.

```
@beEndpoint["GET", "/org/{id}/users"]
func getOrgUsers (conn: ptr[Http.Connection]) {
    var params: Map[String, String] = getRouteParams(conn);
    var id: String = params(String("id"));
    // ...
}
```

The handler signature doesn't change: it still receives only the connection, and you read the params
with these functions:

### getRouteParams

```
func getRouteParams (conn: ptr[Http.Connection]): Map[String, String]
```

Takes the connection and returns a map of the request's params:
* **Keys**: the param names.
* **Values**: the param values, already decoded.

Returns an empty map if the matched route has no params.

### getRouteTemplate

```
func getRouteTemplate (conn: ptr[Http.Connection]): CharsPtr
```

Takes the connection and returns the route the request matched as it was declared, e.g.
`"/org/{id}/users"`. A route without params is returned as is, e.g. `"/messages"`.

Returns `0` if the request didn't match any `beEndpoint` or `wsRoute`.

### getMatchedRoute

```
class RouteMatch {
    def template: CharsPtr;
    def captures: Array[ArchInt];
    def wsRoute: SRef[WsRoute];
}
```

```
func getMatchedRoute (conn: ptr[Http.Connection]): ptr[RouteMatch]
```

Takes the connection and returns a pointer to the request's `RouteMatch`, which holds:
* **template**: the route the request matched, with or without params.
* **captures**: the start and end position of each param's value in the request's URI
  (`Http.getRequestInfo(conn)~cnt.localUri`), in template order. Empty if the route has no params.
* **wsRoute**: the connection's `WsRoute` object. Null for `beEndpoint` requests.

Returns `0` if the request didn't match any `beEndpoint` or `wsRoute`. For `beEndpoint` requests, the
pointer is only valid until the endpoint function returns.

Notes:

* **Precedence is declaration order.** Endpoints are checked in the order they are declared, and
  across files in import order. The first one that matches wins. If `/org/{id}/users` is declared
  before `/org/me/users`, a request for `/org/me/users` goes to the template endpoint with
  `id = "me"`. Declare the more specific endpoint first.
* Don't repeat a param name in the same template. If you do, `getRouteParams` keeps the last one.
* WebPlatform uses the connection's user data (`Http.setUserConnectionData`) to attach data. Don't overwrite it.
* A param name can't be empty, can't contain `{`, and can't start with any of `/ ? # + . ; & * =` characters. A path segment can't hold more than one param (`/v/{t}-{v}` or
  `/v/{a}{b}`); put each param in its own segment, e.g. `/v/{t}/{v}`. A `}` without a matching `{` isn't allowed either. These are build errors.
* WebSocket upgrade requests are only matched with `wsRoute` classes; they never reach a `beEndpoint`.
