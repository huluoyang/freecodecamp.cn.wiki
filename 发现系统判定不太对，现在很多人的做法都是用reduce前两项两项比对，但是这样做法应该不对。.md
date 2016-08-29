https://freecodecamp.cn/challenges/symmetric-difference#?solution=function%20sym()%20%7B%0A%0A%20%20var%20args%20%3D%20Array.prototype.slice.call(arguments)%3B%0A%0A%20%20return%20args.reduce(function%20(a%2C%20b)%20%7B%0A%0A%20%20%20%20return%20filterFunction(a%2C%20b)%0A%20%20%20%20%20%20.concat(filterFunction(b%2C%20a))%0A%20%20%20%20%20%20.filter(function(obj%2C%20index%2C%20arr)%20%7B%0A%20%20%20%20%20%20%20%20return%20arr.indexOf(obj)%20%3D%3D%3D%20index%3B%0A%20%20%20%20%20%20%7D)%3B%0A%20%20%20%20%0A%20%20%20%20function%20filterFunction(a%2C%20b)%20%7B%0A%20%20%20%20%20%20return%20a.filter(function(obj)%20%7B%0A%20%20%20%20%20%20%20%20return%20b.indexOf(obj)%20%3D%3D%3D%20-1%3B%0A%20%20%20%20%20%20%7D)%3B%0A%20%20%20%20%7D%0A%20%20%20%20%0A%20%20%7D)%3B%0A%20%0A%7D%0A%0Asym(%5B1%2C2%2C3%5D%2C%5B2%2C3%2C4%2C3%5D%2C%5B4%2C9%2C3%2C7%5D)%3B%2F%2F%5B1%2C9%2C3%2C7%5D%0A

举例:
sym([1,2,3],[2,3,4,3],[4,9,3,7]);//[1,9,3,7]


对等差分 ：所有只在两个集合其中之一的元素组成的集合

那么3  觉得不应该在结果里面。