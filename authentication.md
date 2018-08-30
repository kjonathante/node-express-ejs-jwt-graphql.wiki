```
exports.authenticate = function( username, password, callback ) {
  db.pool().query({  
    sql: 'SELECT id, password_hash, email_address, first_name, last_name FROM users WHERE username = ?',
    values: [username],
  }, function( error, results, fields) {
    console.log('inside authenticate ', error)
    console.log('inside authenticate ', results)
    if (error) {
      return callback(error)
    }

    if (results.length == 0){
      return callback(new Error('No such user') )
    }else {
      bcrypt.compare(password, results[0].password_hash, function(error, result) {
        if (result == true){
          return callback(null, results[0])
        }else{
          return callback(error)
        }
      })
    }
  })
}
```