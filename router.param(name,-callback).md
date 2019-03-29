### The parameters of the callback function are:

* req, the request object.
* res, the response object.
* next, indicating the next middleware function.
* The value of the name parameter.
* The name of the parameter

For example, when :user is present in a route path, you may map user loading logic to automatically provide req.user to the route, or perform validations on the parameter input.
router.param('user', function(req, res, next, id) {

`  // try to get the user details from the User model and attach it to the request object`
  `User.find(id, function(err, user) {`
    `if (err) {`
      `next(err);`
    `} else if (user) {`
      `req.user = user;`
      `next();`
    `} else {`
      `next(new Error('failed to load user'));`
    `}`
  `});`
`})`;