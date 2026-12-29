# WebPlatform

[[Back]](../README.md)

## Server Functions

A server function is a function that runs on the server and that the frontend calls like any other function.
WebPlatform takes care of everything in between: it sends the call's params to the server, runs the function there,
and gives its result back to the caller.

### Defining a Server Function

Add the `beServerFunction` modifier to a function. The function must return `Possible[T]`, where `T` is the type of
the value it gives back:

```
module Backend {
    @beServerFunction
    func getBackupStatus (projectName: String, backupName: String): Possible[String] {
        if projectName == "" {
            return Possible[String].failure(GenericError.new(String("project_not_found"), String("No project name.")));
        }
        return Possible[String].success(String("completed"));
    }
}
```

- `Possible[T].success(value)` returns a value to the caller.
- `Possible[T].failure(error)` returns both code and message of the error to the caller. 

Any other return type, or no return type, is a build error.

### Param and Result Types

The params and the result travel between the client and the server as JSON.So the type
of every param, and the `T` of `Possible[T]`, must be a type the Json library can `parse`.

[Check the list of these types here](https://github.com/Alusus/Json#supported-types). 

The types are checked when the program is built. An unsupported type gives a build error that points at the type,
or at the class field, followed by a line naming the server function:

```
ERROR SPPH1015: Invalid type element.
  app.alusus (17,16)
WebPlatform: param `id` of server function `getUser` has a type that can't be converted to JSON.
```

That server function isn't generated until the type is fixed.

**Note:** if you use your own class as a param or a result, it must be copyable. Add the copy handlers yourself:

```
class User {
    var name: String;

    handler this~init() {}
    handler this~init(user: ref[this_type]) { this = user }
    handler this = ref[this_type] { this.name = value.name; }
}

module Backend {
    @beServerFunction
    func getUser (id: Int): Possible[User] { ... }
}
```

Or use `Spp.astMgr.insertCopyHandlers`, which adds them for you:

```
class User {
    var name: String;

    handler this~init() {}
    preprocess { Spp.astMgr.insertCopyHandlers(this_type~ast) }
}
```

### Validating Params

**A server function is a public HTTP endpoint.** The generated function sends its params as JSON in a `POST`
request to an address like `/_sf/Backend_getBackupStatus`. That address isn't secret: anyone can see it in the
browser's network panel or in the page's code, and send it any request they like, without actually calling the function.

Your function then runs with these params. So treat them like any input from the network, and **validate them in
the server function** before using them.

### Calling a Server Function

Call it from the frontend with the same name and the same params. Instead of `Possible[T]`, the call returns a
promise, `SRef[Promises.Promise[T]]`, because the result arrives later from the server:

```
Backend.getBackupStatus(String("my-project"), String("backup_1")).then[Int](
    closure (status: String, p: ref[Promises.Promise[Int]]) {
        statusLabel.setText(status);
        p.resolve(0);
    }
).catch(closure (err: SRef[Error], p: ref[Promises.Promise[Int]]) {
    statusLabel.setText(err.getMessage());
    p.resolve(0);
});
```

The promise is:

- **resolved** with the value the function passed to `Possible[T].success`.
- **rejected** with an `Error` whose code (`getCode()`) and message (`getMessage()`) tell you what went wrong.

### Errors

Use the error's code to tell the cases apart. The error is one of the following.

**The error returned by your function.** If the function returns `Possible[T].failure(error)`, the promise is
rejected with that error's code and message, unchanged.

**An error from WebPlatform.** These codes are in `WebPlatform.Errors`:

- **`SERVER_FUNCTION_NETWORK_ERROR`**: No answer from the server: the call timed out, or the connection was lost.
  **The function may or may not have run.**
- **`SERVER_FUNCTION_REQUEST_TOO_LARGE`**: The call's params are larger than the server accepts (1 MiB by default,
  see [Configuration](#configuration)). The function didn't run.
- **`SERVER_FUNCTION_INVALID_ARGS`**: The request's body isn't a JSON object. This doesn't happen with calls made
  through the generated function, only with requests sent by other means. The function didn't run.
- **`SERVER_FUNCTION_UNEXPECTED_RESPONSE`**: The reply didn't come from a server function. For example, a proxy in
  front of the server answered with an error page. The message is the HTTP status, e.g. `502`.

### Authentication, Cookies and Timeout

Since a call is an HTTP request as we said earlier, it can carry an auth token and cookies, and it has a timeout.

#### On the Frontend: `serverFunctionSettings`

`WebPlatform.serverFunctionSettings` holds the settings used by every server function call:

- **`authToken`**: Sent with every call in the header `Authorization: Bearer <authToken>`. This header isn't sent when it's empty.

- **`timeoutMs`**: How long a call waits for an answer, in milliseconds, before it fails with
  `SERVER_FUNCTION_NETWORK_ERROR`. The default is `10000` (10 seconds).

Set the token once, after login, and clear it on logout:

```
WebPlatform.serverFunctionSettings.authToken = token;      // after login
WebPlatform.serverFunctionSettings.authToken = String();   // on logout
WebPlatform.serverFunctionSettings.timeoutMs = 20000;      // optional: wait up to 20 seconds
```

#### On the Server: Reading the Token and Cookies

Inside a server function, read the request's data with these functions:

- **`WebPlatform.getRequestAuthToken()`**: The token sent with `authToken`, without the `Bearer ` prefix.
- **`WebPlatform.getRequestCookie(name)`**: The value of the cookie `name`. The browser sends the page's cookies with
  every call by itself.

Both return an empty string when there's no such value, or when called outside a server function call.

```
module Backend {
    @beServerFunction
    func getBackupStatus (projectName: String, backupName: String): Possible[String] {
        var token: String = WebPlatform.getRequestAuthToken();
        if token == "" or not isValidToken(token) {
            return Possible[String].failure(GenericError.new(String("unauthorized"), String("Please log in.")));
        }
        ...
    }
}
```

Anyone can send a request to a server function's address, so check the token in every server function that needs
a logged-in user, the same way you validate its params.

### Configuration

Two settings are read from environment variables. If a variable isn't set, its default is used.

- **`SERVER_FUNCTION_URI_PREFIX`** (default `/_sf/`): The start of every server function's address. Change it if
  `/_sf/` clashes with another route of your app, or with a path a proxy in front of the server uses. It must start
  and end with `/`.
- **`SERVER_FUNCTION_MAX_BODY_SIZE`** (default `1048576`, 1 MiB): The largest request body the server function
  accepts, in bytes. A larger call fails with `SERVER_FUNCTION_REQUEST_TOO_LARGE`.

```
SERVER_FUNCTION_URI_PREFIX=/rpc/ SERVER_FUNCTION_MAX_BODY_SIZE=5242880 alusus main.alusus
```
