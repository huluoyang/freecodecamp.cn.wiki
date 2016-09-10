//Setup
var contacts = [
    {
        "firstName": "Akira",
        "lastName": "Laine",
        "number": "0543236543",
        "likes": ["Pizza", "Coding", "Brownie Points"]
    },
    {
        "firstName": "Harry",
        "lastName": "Potter",
        "number": "0994372684",
        "likes": ["Hogwarts", "Magic", "Hagrid"]
    },
    {
        "firstName": "Sherlock",
        "lastName": "Holmes",
        "number": "0487345643",
        "likes": ["Intriguing Cases", "Violin"]
    },
    {
        "firstName": "Kristian",
        "lastName": "Vos",
        "number": "unknown",
        "likes": ["Javascript", "Gaming", "Foxes"]
    }
];


function lookUp(firstName, prop){
// Only change code below this line
  var p = "";
  for(var i = 0;i<contacts.length;i++){
   if(contacts[i].firstName==firstName && contacts[i].hasOwnProperty(prop)){
     p = contacts[i][prop];
   } 
if((contacts[i].firstName!=firstName)){
     p =  "No such contact";
   } 
    if(contacts[i].hasOwnProperty(prop)===false){
      p =  "No such property";
   }
  }
// Only change code above this line
  return p;
}

// Change these values to test your function
lookUp("Sherlock", "likes");