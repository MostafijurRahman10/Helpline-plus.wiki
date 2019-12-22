# PHP code to check whether a number is prime or Not 
## public function primeCheck($number)
  {
	$flag=1;
	if ($number == 1 || $number == 2) 
		return 0; 
			
	for ($count = 2; $count <= $number/2; $count++)
	{ 
		if ($number % $count == 0)
			{
				flag=0;
				return flag;
			}
	} 
	
	if($flag==1)
		return 1; 
 }
 


# find out the largest number among three integers

## function maxElement($num1,$num2,$num3){
     
      if($num1>$num2 && $num1>$num3){
        echo $num1;
      }
      else{
        if($num2>$num1 && $num2>$num3){
          echo $num2;
        }
        else
          echo $num3;
      }


# Problem Documentation

~~~php
<?php


/**
  *This class is named as Math that contains some methods

  *which will determine the maximum number between three number 

  *and check whether a number is prime or not 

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
    
  public function primeCheck($number)
  {
	$flag=1;
	if ($number == 1 || $number == 2) 
		return 0; 
			
	for ($count = 2; $count <= $number/2; $count++)
	{ 
		if ($number % $count == 0)
			{
				flag=0;
				return flag;
			}
	} 
	
	if($flag==1)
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
	
	
	
	
  public function maxElement($num1,$num2,$num3)

  { 
    if($num1>$num2 && $num1>$num3)
   {
    echo $num1;
   }
    elseif($num2>$num1 && $num2>$num3)
   {
      echo $num2;
   }
    else
      echo $num3;
  }


}	
	
?>

~~~php




