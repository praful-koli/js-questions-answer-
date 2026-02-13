# JavaScript Practice – Arrays & Objects

---


1. Write a function that uses `forEach()` to calculate the total sum of an array.✅
   function sum(arr) {
    let sum = 0;
      arr.forEach((ele)=> {
        sum = sum + ele
        })
        return sum;
   }




2. Write a function that uses `map()` to return a new array where each number is squared.✅

  function squared(arr){
    let newArr =  arr.map((ele) => ele*2)
  }

  console.log(squared([10,20,30,40]))




3. Write a function that uses `filter()` to return only numbers greater than 50.✅
   functionn greater(arr) {
      let newArr = arr.filter((ele)=> ele>50)
   }

   console.log(greater([10,40,60,55,1,100]))




4. Write a function that checks whether two values are strictly equal using `===`.✅
   function isEqual(a ,b) {
     return a === b
   }
   console.log((isEqual(1,"1")?
       "Both are equal"
   :
      "Not equal"
   ))




5. Write a function that demonstrates array mutability by modifying the original array using `push()`.✅
  function demonstrateArrayMutability() {

  let fruits = ["apple", "banana"];

  console.log("Before push:", fruits);

  fruits.push("orange");

  console.log("After push:", fruits);
 }

demonstrateArrayMutability();





6. Write a function that removes the last element immutably (without modifying original array).✅
  function removeEle(arr) {
    let newArr = arr.slice(0,-1)
    return newArr
  }

let numbers = [1, 2, 3, 4];
let result = removeEle(numbers)
console.log("Original array:", numbers); 
console.log("New array:", result);  




7. Write a function that sorts numbers in ascending order using a proper compare function.✅
   function sort(arr) {
   arr.sort((a,b)=> a-b)
}
arr = [12,43,1,5,3]
console.log(arr)
sort(arr)
console.log(arr)




8. Write a function that sorts strings alphabetically.✅
function sortArray(arr) {
  return arr.slice().sort();
}

let arr = ["praful", "jack", "rohit", "virat"];
console.log("Original:", arr);
let sortedArr = sortArray(arr);
console.log("Sorted:", sortedArr);
console.log("Still original:", arr);




9. Write a function that reverses an array without using `reverse()`.✅
     function sort(arr) {
   arr.sort((a,b)=> b-a)
}
arr = [12,43,1,5,3]
console.log(arr)
sort(arr)
console.log(arr)





10. Write a function that merges two arrays using `concat()` and returns the result.✅
  function mergeTowStr(str1, str2) {
   let newstr = str1.concat(str2)
   return  newstr
}

console.log(mergeTowStr("praful" , " koli")) 
  



11. Write a function that merges two arrays and removes duplicate values.❌
   

12. Write a function that manually checks whether a value exists in an array (without using `includes()`).✅

   function checkValueExists(arr, value) {
     return arr.some((ele) => ele === value)
   }

   const arr = [10,20,30,40,50];
   console.log(checkValueExists(arr,10))




13. Write a function that uses `includes()` to check if an array contains a specific value.✅
    function isContains(arr , val) {
        return arr.includes(val)
    }
    const numbers = [10, 20, 30, 40];

console.log(containsValue(numbers, 20)); 
console.log(containsValue(numbers, 50)); 





14. Write a function that filters strings starting with "A" using `startsWith()`.✅
    function filterStringsStartingWithA(str) {
       return arr.filter((ele) => ele.startsWith('A'))
    }

   const str = ["Apple", "Banana", "Avocado", "Cherry", "Apricot", "Mango"];

   console.log(filterStringsStartingWithA(str))





15. Write a function that uses `find()` to return the first number greater than 100.✅

function findFirstGreaterThan100(arr) {
      return arr.find((ele) => ele > 100)
   }

 const arr = [1,21,57,111,33,590];
 console.log(findFirstGreaterThan100(arr))



16. Create an object and write a function that returns all its keys using a loop.✅
const student = {
     firstName: "praful",
     lastName: "koli",
     age: 21,
     isEnrolled: true,
     courses: ["Computer Science", "Physics"],
     greet: function() {
       console.log(`Hello, my name is ${this.firstName}`);
     }
}

  function printAllObjectKeys(student) {
     Object.keys(student).forEach((key)=> console.log(key, " " ))
  }


17. Write a function that adds a new property to an object immutably.
❌❌




18. Write a function that updates a property in an object✅
function updateProperty(obj, key, value) {
  obj[key] = value;
  return obj;
}

const person = { name: "Alice", age: 25 };
updateProperty(person, "age", 26);

console.log(person);


19. Write a function that checks whether a specific key exists inside an object.✅
 const student = {
     firstName: "praful",
     lastName: "koli",
     age: 21,
     isEnrolled: true,
     courses: ["Computer Science", "Physics"],
     greet: function() {
       console.log(`Hello, my name is ${this.firstName}`);
     }
}
  function isKeyExists(obj, isKey) {
    return Object.keys(obj).some((key) => key === isKey)
  }
  console.log(isKeyExists(student , age))

20. Write a function that converts an object into an array of key-value pairs.✅
     const student = {
     firstName: "praful",
     lastName: "koli",
     age: 21,
     isEnrolled: true,
     courses: ["Computer Science", "Physics"],
     greet: function() {
       console.log(`Hello, my name is ${this.firstName}`);
     }
}
function convertObectIntoArray(obj) {
   return Object.entries(obj)
}

console.log(convertObectIntoArray(student))
