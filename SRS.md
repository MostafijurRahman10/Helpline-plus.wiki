


North South University
Fall Semester 2019
Subject: CSE 327
Section: 06
Faculty: MMA1


Helpline Plus
Submitted by
 
Mostafijur   Rahman      ID   1611633042
Shabbir     Ahmed        ID:   1621012042
Rakibul      Islam       ID:  1620408042
                                                                	



# Table of Contents
### CHAPTER 1	
### Introduction	
1.1 Purpose	
1.2 Intended Audience	
1.3 Intended Use	
1.4 Product Scope	
1.5 Risk Definition	
### CHAPTER 2	
## Overall Description	
2.1 User Classes and Characteristics	
2.2 User Needs	
2.3 Operating Environment	
2.4 Constraints	
2.5 Assumptions	
### CHAPTER 3	
## Requirements	
### Functional Requirements	
### Non Functional Requirements	

                         
				

# 1. Introduction::

## 1.1 Purpose::
• The “Helpline Plus”  web application is intended to provide an efficient solution for patients as well as doctors and health professionals through a single gateway using the internet as the sole medium. It will enable patients to find all kinds of medical needs like Doctor’s appointment, hospitals, diagnostic centers, pharmacy, blood bank etc. on online without having to visit the medical centers physically. The administration module will enable a system administrator to maintain various lists of user’s emergency needs. 

## 1.2 Intended Audience::

This website is going to be designed for the normal user,patient and who needs emergency service like fire brigade,blood,security service so on from all over the country from different places. 

## 1.3 Intend Use::

•E-medical refers to the process of ensuring health-care services via online. And it is important because it allows patients to have a better and instant healthcare and many more emergency medical needs like blood donation, pharmacy service, ambulance service within a very short amount of time only using internet. The main advantage of online medical help line is that it enables users to have emergency healthcare without being able to physically present at hospitals thus saves a lot of times, energy and money.

## 1.4 Product Scope::
• HP is aimed towards the patients and doctors who can provide and take services from each other. This project envisages bridging the gap between the doctors, the patients and the normal users and ensure a real time helpline service which will response as quick as possible. MPH	 should be user-friendly, ‘quick to learn’ and reliable software for the above purpose. MPH is intended to be a stand-alone product and should not depend on the availability of other software. It should run on both UNIX and Windows based platform.

## 1.5 Risk Definition::
Online medical plus can be a real time saver and efficient to use. It can make life easy and risk free. Just make sure you use the right risk management measures, so that your privacy and status is protected. 



## Chapter 2


## 2. Overall Description::

### 2.1	User Classes and Characteristics

In our website there will be two type of user. Primary user and Secondary user. All the visiting persons of our website will be our primary user and there will be admin of our website who will be the secondary user.

A primary user will able see the content of our website, post on our website and delete his/her post from the website. Primary user will also be to track the event location. A secondary user will be able to control the website. He/ She will be able delete any post of a user if necessary, block a user from the website. 
A user must open an account on the website with his email id to get access to the website.

### 2.2 User Needs	
•User:administrator
The Administrator is the super user and has complete control over all the activities that can be performed. The application notifies the administrator of all help based requests, and the administrator can then approve or reject them. The administrator also manages the list of available hospitals, pharmacies etc. The administrator can also view and delete entries in the any list.

•User: Patients.
 Patient can contact with emergency service provider like ambulance service,blood service,hospital and request for respective service needed. The user can also decide to close account temporarily and remove it from the website.

•User: Doctors
 A doctor can response to any request from patients and also can check their profile information and contact with them via chat interfaces and vice versa. The user can also decide to close account temporarily and remove it from the website.

## 2.3 Operating Environment 
As we are going to build a responsive web application, our application will able to run on any 	operating system and device that supports HTML5, CSS3, Php, Laravel ..

## 2.4 Constraints	
•There is no maintainability of back up so availability will get affected.
•Limited to HTTP/HTTPS.
•No multilingual support Currently the only constraint of our project is lack of money as we would like have our own 	dedicated server for the website.


## 2.5 Assumptions 

•Client/User has an active Internet Connection or has access to one to view the Website.
•Client/User runs an operating system which Supports Internet Browsing.
•Our website will not be violating any Internet Ethnic or Cultural Rules and won't be blocked by the Telecommunication regulatory commission.
•Device screen size: There could be different size or type of monitor in future. We may need to change the interface of our website


### Chapter 3

## Requirements

### 3.1	Functional Requirements


|As a User |I want to | So that
|----------|----------|--------|
|1.As a user | sign in/sign up to the website| I can access and exit the system any time|  
|2.As a patient | know doctors information like their name,email id’s,which specialist and their available service time| i can communicate further|
|3.As a patient |hospitals information like name ,category,email id’s ,location |I can Find nearest hospital to our location and get access to their HOTLINE!|
|4. As a patient|to know is there any available blood donor nearby|get to know about the availability of desired blood group and for emergency, request donors for blood|
|5.Normal user|security officials details like category,position ,phone number|I can Get immediate support from our nearest security services|
|6.Normal user|need  fire station information|I can Call Fire Brigade for urgent help nearest to our doorsteps|
|7.Normal user|searching  option| I don’t go through all the other unnecessary info|
|8.Normal user|emergency  comment ,post and messaging option|I can have discussion about my query|


## Confirmation
| Index no | Success | Failure |
|----------|---------|---------|
|User 1|valid user signed in a. “Remember me” ticked-automatic login next time. b. “Remember me” not ticked – force login next time| display message: a. “Email address in wrong format” b. “Incorrect user name, please try again” c. “Incorrect password, please try again” d. “Service unavailable – please try again later|
|User 2|Valid patient will see a. show doctors name b. show which specialist c. show doctors email id d. show service time |Display message: a. search valid  doctor and try again b.wrong input try again|
|User 3|Valid patient will see a.  show  hospital  name b. show  hospital   category c. show email id d. show exact location |Display message: a. search valid  hospital and try again b.Wrong input and try again|
|User 4|Valid patient will see a. show   available blood donor b. show  blood group c. show email id d. show phone number| Display message: a. search valid  blood group and try again b. search valid  blood donor and try again c.b.Wrong input and try again|
|User 5|Valid user will see  a. show   security category b. show phone number c. show position |Display message: a. search valid  security officials and try again b.b.Wrong input and try again|
|User 6|Valid user will see a. show   nearest fire station b. show  fire station location c. show contact number| Display message: a. search valid  fire station and try again b.Wrong input and try again|
|User 7|User with valid search a. will be able to see all the same categorized searched post | User with invalid search a. will be told searched category not found|
|User 8|Signed in member will be able to a. post comment b. edit comment c. delete comment d. block user| Unsigned member will be asked to a. register on the site b. sign in for being able to comment|
















	

 


## 3.2	Non Functional Requirements

## Performance Requirements
- Performance of the system should be fast and accurate.
- System shall handle expected and unexpected errors.
- Should be able to handle large amount of data

## Safety Requirements
- Must be two server one main server and backup server.

## Security Requirements
- User authentication and validation of members using their unique member ID.
- Proper accountability which include not allowing a member to see other members account.
- Only administrator will see and manage all members account.
- Proper user authentication should be provided.






