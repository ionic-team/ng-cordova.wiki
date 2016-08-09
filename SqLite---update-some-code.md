From new version some fields: 
* location -> Mandatory.

So code update to:

`module.controller('MyCtrl', function($scope, $cordovaSQLite) {`

  `var db = $cordovaSQLite.openDB({ name: "my.db", location:'default' });`

  `// for opening a background db:`
  `var db = $cordovaSQLite.openDB({ name: "my.db", bgType: 1, location:'default' });`

  `$scope.execute = function() {`
    `var query = "INSERT INTO test_table (data, data_num) VALUES (?,?)";`
    `$cordovaSQLite.execute(db, query, ["test", 100]).then(function(res) {`
      `console.log("insertId: " + res.insertId);`
    `}, function (err) {`
      `console.error(err);`
    `});`
  `};`

`});`

