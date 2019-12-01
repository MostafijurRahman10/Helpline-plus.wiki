# PHP code to check whether a number is prime or Not 
## public function PrimeCheck($Number)
  {
	$Flag=1;
	if ($Number == 1 || $Number == 2) 
		return 0; 
			
	for ($Count = 2; $Count <= $Number/2; $Count++)
	{ 
		if ($Number % $Count == 0)
			{
				Flag=0;
				return Flag;
			}
	} 
	
	if($Flag==1)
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


# Problem Documentation

~~~php
<?php


/**
  *This class is named as Math that contains some methods

  *which will determine maximum number between three number 

  *and check wheather a number is prime or not 

*/


class Math()
{



/**

   *Default constructor

*/


   public function __construct
   { 
        echo "The class Math was initiated!"

   } 



/**

   *Default destructor

*/



  public function __destruct() 
  {

    echo "The class has been destroyed";
  }



/**
  * This function will check wheather a given input is even prime or not 
  * @param -int $Number - User input can be any real number 
  * @return - boolean value

  * @access public

  */
    
  public function PrimeCheck($Number)
  {
	$Flag=1;
	if ($Number == 1 || $Number == 2) 
		return 0; 
			
	for ($Count = 2; $Count <= $Number/2; $Count++)
	{ 
		if ($Number % $Count == 0)
			{
				Flag=0;
				return Flag;
			}
	} 
	
	if($Flag==1)
		return 1; 
 }
	
	
/**
  * @uses- This function will determine the maximum element of three input
  * User will input three numbers and this function will take them as parameters 
  *and calculate which one the maximum and print its value 

  * @param -int $Num1,$Num2,$Num3 - User input can be any real number
  * @access public
  * @return - void
  */	
	
	
	
	
  public function MaxElement($Num1,$Num2,$Num3)

  { 
    if($Num1>$Num2 && $Num1>$Num3)
   {
    echo $Num1;
   }
    elseif($num2>$Num1 && $Num2>$Num3)
   {
      echo $Num2;
   }
    else
      echo $Num3;
  }


}	
	
?>

~~~php




