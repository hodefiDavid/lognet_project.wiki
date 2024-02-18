# this data base save and maintains the functionality of the server 

## there is 3 tables

## OTP
* **email** is **otp_key** of the user 
* **optcode** hold the code that send to the customer in order to change one password 
* **date** hold the date of the creation of the otp, after 5 minutes the code is not valid

![image](https://github.com/hodefiDavid/lognet_project/assets/73063199/4ffb71fd-cd82-45f1-8c56-ca9b04a54549)


## city
*  **id **number that unique for each city 
*  **name **of the city
*  **lat,lng** holds the coordinates of the city 
*  **country** that the city is in  
![image](https://github.com/hodefiDavid/lognet_project/assets/73063199/46b63fe5-a136-4132-9c7b-86dc2aa2981e)

## customer
![image](https://github.com/hodefiDavid/lognet_project/assets/73063199/a8dfef3d-649b-46e6-b056-1e875117a51a)
* **id **number that unique for each customer
* **email** of the customer
* **password** hold the password of the customer
* **firsname , lastname** additional info of the customer 


