233 

var a = [];

function findLongestWord(str) {
  var arrayOfStrings = str.split(" ");
  var b = arrayOfStrings.length;
  for (var i=0; i < b; i++) {
     a.push(arrayOfStrings[i].length);
  }
  
 var res = [];
 var json = {};
 for(var j = 0; j < a.length; j++){
  if(!json[a[j]]){
   res.push(a[j]);
   json[a[j]] = 1;
  }
 }
  
  res.sort(function(a, b) {
  return b - a;
});
  return res[0];

}

findLongestWord("May the force be with you");


findLongestWord("May the force be with you") 应该返回 5.   我结果返回的是5，不知道为什么告诉我错误

