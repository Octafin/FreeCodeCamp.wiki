Issue with exercise Pig Latin:

``function translatePigLatin(str) {``
  
  ``var vowels = ["a", "e", "i", "o", "u"];``
  ``var add = "way";  ``
  ``var first = str.charAt(0);``
  ``var second = str.charAt(1);``
    
  ``for ( i = 0; i < vowels.length; i++) {``
    
    ``if (first !== vowels[i] && second !== vowels[i]){``
      
      ``var ending = str.charAt(0) + str.charAt(1) + "ay";``
      ``var otherStr = str.slice(2) + ending;``
      
      ``return otherStr;``
      
    ``} if (first !== vowels[i] && second === vowels[i])  {``
               
      ``var end = str.charAt(0) + "ay";``
                   
      ``var newStr = str.slice(1) + end;``
      
      ``return newStr;``
     
    ``} if (first === vowels[i]) {``
      ``return str.concat(add);``
    ``}``
    ``} }``

``translatePigLatin("eight")``;