```
exports.findById = function( id, callback ) {
  db.pool().query({  
    sql: 'SELECT username FROM users WHERE id = ?',
    values: [id],
  }, function( error, results, fields) {
    console.log('inside authenticate ', error)
    console.log('inside authenticate ', results)
    if (error) {
      return callback(error)
    }

    if (results.length == 0){
      return callback(new Error('No such user') )
    }else {
      return callback(null, results[0])
    }
  })
}
```