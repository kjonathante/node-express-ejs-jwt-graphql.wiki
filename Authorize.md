```
exports.authorize = function( req, res, next ) {
  use.findById( req.session.userId, function( error, results ) {
    if (error) {
      return next(error)
    } else {
      return next()
    }
  })
}
```