The language for this project will be in Javascript, and whenever there is something that must be updated to the server, put the data in an array, and send the array through an `Update();` function. An example is `function keyLogger() { 
  var key = recordKey();
  Update([key]);
 }`