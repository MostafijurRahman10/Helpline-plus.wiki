# PHP code to check whether a number is prime or Not 
## function PrimeCheck($Number){ 
    if ($Number == 1) 
    return 0; 
    for ($Count = 2; $Count <= $Number/2; $Count++){ 
        if ($Number % $Count == 0) 
            return 0; 
    } 
    return 1; 
} 
 


# find out the largest number among three integers

## function MaxElement($Num1,$Num2,$Num3){
     
      if($Num1>$Num2 && $Num1>$Num3){
        echo $Num1;
      }
      else{
        if($num2>$Num1 && $Num2>$Num3){
          echo $Num2;
        }
        else
          echo $Num3;
      }
