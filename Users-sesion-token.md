To secure our application we are using jsonwebtokens. JSON Web Token (JWT) is an open standard that defines a compact and self-contained way to securely transmit information between parties as a JSON object. This information can be verified and reliable because it is digitally signed.
First install jsonwebtokens https://www.npmjs.com/package/jsonwebtoken.

1.  We create a helper in the helpers folder that generates a jsonwebtoken, we use that helper when we create an user or login.
2. A middleware call auth was created in the polices folder, with this middleware we can protect our routes, to pass the middleware we have to attach a valid token in the header or the request will be rejected.
3. In config in police.js there you can indicate which routes should be protected by the created middleware.
4. Also now if you make a protected route in the function you can access to the user properties by writing req.user.